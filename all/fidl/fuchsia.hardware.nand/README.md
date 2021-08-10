<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.nand

<p>NandOperation's are submitted for processing via the queue() method of the
Nand Protocol. Once submitted, the contents of the NandOperation may be modified
while it's being processed.</p>
<p>The completion_cb() must eventually be called upon success or failure and
at that point the cookie field must contain whatever value was in it when
the NandOperation was originally queued.</p>
<p>corrected_bit_flips are always related to nand_info.ecc_bits, so it is
possible to obtain a value that is larger than what is being read (in the oob
case). On the other hand, if errors cannot be corrected, the operation will
fail, and corrected_bit_flips will be undefined.</p>


## **PROTOCOLS**

## Nand {#Nand}
*Defined in [fuchsia.hardware.nand/nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.nand/nand.fidl;l=134)*



### GetFactoryBadBlockList {#Nand.GetFactoryBadBlockList}

<p>Gets the list of bad erase blocks, as reported by the nand manufacturer.
This should only be called before writing any data to the nand, and the
returned data should be saved somewhere else, along blocks that become
bad after they've been in use.</p>


#### Request {#Nand.GetFactoryBadBlockList_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Nand.GetFactoryBadBlockList_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>bad_blocks</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>

### Query {#Nand.Query}

<p>Obtains the parameters of the nand device and the required
size of |NandOperation|. The |NandOperation| submitted via Queue() must have
<code>nand_op_size - sizeof(NandOperation)</code> bytes available at the end of the
structure for the use of the driver.</p>


#### Request {#Nand.Query_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Nand.Query_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.nandinfo/'>fuchsia.hardware.nandinfo</a>/<a class='link' href='../fuchsia.hardware.nandinfo/#NandInfo'>NandInfo</a></code>
            </td>
        </tr><tr>
            <td><code>nand_op_size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### Queue {#Nand.Queue}

<p>Submits an IO request for processing. Success or failure will be reported
via the callback. The callback may be called before the Queue() method returns.
Should return ZX_ERR_IO <em>only</em> when error ocurred due to underlying hardware.
When the hardware is not able to correct all bitflips for a page, the
driver should return ZX_ERR_IO_DATA_INTEGRITY.</p>


#### Request {#Nand.Queue_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#NandOperation'>NandOperation</a></code>
            </td>
        </tr></table>


#### Response {#Nand.Queue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#NandOperation'>NandOperation</a></code>
            </td>
        </tr></table>

## RamNand {#RamNand}
*Defined in [fuchsia.hardware.nand/ram-nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nand/ram-nand.fidl;l=84)*



### Unlink {#RamNand.Unlink}

<p>Removes the device.</p>


#### Request {#RamNand.Unlink_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#RamNand.Unlink_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## RamNandCtl {#RamNandCtl}
*Defined in [fuchsia.hardware.nand/ram-nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nand/ram-nand.fidl;l=72)*



### CreateDevice {#RamNandCtl.CreateDevice}

<p>Creates a new ram-nand device. On success, returns the device's name (not the full
topological name, just the last component).</p>


#### Request {#RamNandCtl.CreateDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#RamNandInfo'>RamNandInfo</a></code>
            </td>
        </tr></table>


#### Response {#RamNandCtl.CreateDevice_Response}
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



## **STRUCTS**

### Info  {#Info data-text="Info"}
*Defined in [fuchsia.hardware.nand/nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nand/nand.fidl;l=21)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Info.page_size">
            <td><code>page_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.pages_per_block">
            <td><code>pages_per_block</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.num_blocks">
            <td><code>num_blocks</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.ecc_bits">
            <td><code>ecc_bits</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.oob_size">
            <td><code>oob_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.nand_class">
            <td><code>nand_class</code></td>
            <td>
                <code><a class='link' href='#Class'>Class</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Info.partition_guid">
            <td><code>partition_guid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### NandErase  {#NandErase data-text="NandErase"}
*Defined in [fuchsia.hardware.nand/nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.nand/nand.fidl;l=107)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NandErase.command">
            <td><code>command</code></td>
            <td>
                <code><a class='link' href='#NandOp'>NandOp</a></code>
            </td>
            <td><p>Command.</p>

</td>
            <td>No default</td>
        </tr><tr id="NandErase.first_block">
            <td><code>first_block</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Offset into nand, in erase blocks.</p>

</td>
            <td>No default</td>
        </tr><tr id="NandErase.num_blocks">
            <td><code>num_blocks</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of blocks to erase. (0 is invalid).</p>

</td>
            <td>No default</td>
        </tr>
</table>

### NandReadWrite [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NandReadWrite data-text="NandReadWrite"}
*Defined in [fuchsia.hardware.nand/nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.nand/nand.fidl;l=56)*

<p>A single operation can read or write an arbitrary number of pages,
including out of band (OOB) data for each page. If either regular
data or OOB is not required, the relevant VMO handle should be set to
ZX_HANDLE_INVALID.</p>
<p>Note that length dictates the number of pages to access, regardless
of the type of data requested: regular data, OOB or both.</p>
<p>The OOB data will be copied to (and from) a contiguous memory range
starting at the given offset. Note that said offset is given in nand
pages even though OOB is just a handful of bytes per page. In other
words, after said offset, the OOB data for each page is located
nand_info.oob_size bytes apart.</p>
<p>For example, to read 5 pages worth of data + OOB, with page size of
2 kB and 16 bytes of OOB per page, setting:</p>
<pre><code> data_vmo = oob_vmo = vmo_handle
 length = 5
 offset_nand = 20
 offset_data_vmo = 0
 offset_oob_vmo = 5
</code></pre>
<p>will transfer pages [20, 24] to the first 2048 * 5 bytes of the vmo,
followed by 16 * 5 bytes of OOB data starting at offset 2048 * 5.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NandReadWrite.command">
            <td><code>command</code></td>
            <td>
                <code><a class='link' href='#NandOp'>NandOp</a></code>
            </td>
            <td><p>Command.</p>

</td>
            <td>No default</td>
        </tr><tr id="NandReadWrite.data_vmo">
            <td><code>data_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>vmo of data to read or write.</p>

</td>
            <td>No default</td>
        </tr><tr id="NandReadWrite.oob_vmo">
            <td><code>oob_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>vmo of OOB data to read or write.</p>

</td>
            <td>No default</td>
        </tr><tr id="NandReadWrite.length">
            <td><code>length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of pages to access.
(0 is invalid).</p>

</td>
            <td>No default</td>
        </tr><tr id="NandReadWrite.offset_nand">
            <td><code>offset_nand</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Offset into nand, in pages.</p>

</td>
            <td>No default</td>
        </tr><tr id="NandReadWrite.offset_data_vmo">
            <td><code>offset_data_vmo</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Data vmo offset in (nand) pages.</p>

</td>
            <td>No default</td>
        </tr><tr id="NandReadWrite.offset_oob_vmo">
            <td><code>offset_oob_vmo</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>OOB vmo offset in (nand) pages.</p>

</td>
            <td>No default</td>
        </tr><tr id="NandReadWrite.corrected_bit_flips">
            <td><code>corrected_bit_flips</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Return value from READ_DATA, max corrected bit flips in any
underlying ECC chunk read. The caller can compare this value
against ecc_bits to decide whether the nand erase block needs to
be recycled.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### NandReadWriteBytes [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NandReadWriteBytes data-text="NandReadWriteBytes"}
*Defined in [fuchsia.hardware.nand/nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.nand/nand.fidl;l=89)*

<p>This is the same as |NandReadWrite|, except all values are in bytes rather
than pages. This doesn't support reading/writing OOB data.
Not supported by all NAND devices.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NandReadWriteBytes.command">
            <td><code>command</code></td>
            <td>
                <code><a class='link' href='#NandOp'>NandOp</a></code>
            </td>
            <td><p>Command.</p>

</td>
            <td>No default</td>
        </tr><tr id="NandReadWriteBytes.data_vmo">
            <td><code>data_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>vmo of data to read or write.</p>

</td>
            <td>No default</td>
        </tr><tr id="NandReadWriteBytes.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes to read or write.
0 is invalid.</p>

</td>
            <td>No default</td>
        </tr><tr id="NandReadWriteBytes.offset_nand">
            <td><code>offset_nand</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset into nand, in bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="NandReadWriteBytes.offset_data_vmo">
            <td><code>offset_data_vmo</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Data vmo offset in bytes.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Partition  {#Partition data-text="Partition"}
*Defined in [fuchsia.hardware.nand/ram-nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nand/ram-nand.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Partition.type_guid">
            <td><code>type_guid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td><p>GUID specifying the format and use of data stored in the partition.</p>

</td>
            <td>No default</td>
        </tr><tr id="Partition.unique_guid">
            <td><code>unique_guid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td><p>GUID unique to this partition.</p>

</td>
            <td>No default</td>
        </tr><tr id="Partition.first_block">
            <td><code>first_block</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>First and last block occupied by this partition.</p>

</td>
            <td>No default</td>
        </tr><tr id="Partition.last_block">
            <td><code>last_block</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Partition.copy_count">
            <td><code>copy_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of data copies and offset between each data copy (if relevant).</p>

</td>
            <td>No default</td>
        </tr><tr id="Partition.copy_byte_offset">
            <td><code>copy_byte_offset</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Partition.name">
            <td><code>name</code></td>
            <td>
                <code>uint8[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Partition.hidden">
            <td><code>hidden</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Not a user-visible partition.</p>

</td>
            <td>No default</td>
        </tr><tr id="Partition.bbt">
            <td><code>bbt</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Contains a legacy bad block table.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### PartitionMap  {#PartitionMap data-text="PartitionMap"}
*Defined in [fuchsia.hardware.nand/ram-nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nand/ram-nand.fidl;l=38)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PartitionMap.device_guid">
            <td><code>device_guid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PartitionMap.partition_count">
            <td><code>partition_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of partitions in the map.</p>

</td>
            <td>No default</td>
        </tr><tr id="PartitionMap.partitions">
            <td><code>partitions</code></td>
            <td>
                <code>[10]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RamNandInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RamNandInfo data-text="RamNandInfo"}
*Defined in [fuchsia.hardware.nand/ram-nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nand/ram-nand.fidl;l=48)*

<p>Defines how a newly created ram-nand volume should operate.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RamNandInfo.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
            <td><p>VMO to use as backing store for nand device. Size should match size of <code>nand_info</code>.
If a vmo is not provided, the device will create its own buffer and initialize it to be
empty (all 1s).</p>

</td>
            <td>No default</td>
        </tr><tr id="RamNandInfo.nand_info">
            <td><code>nand_info</code></td>
            <td>
                <code><a class='link' href='#Info'>Info</a></code>
            </td>
            <td><p>The desired &quot;chip&quot; configuration.</p>

</td>
            <td>No default</td>
        </tr><tr id="RamNandInfo.partition_map">
            <td><code>partition_map</code></td>
            <td>
                <code><a class='link' href='#PartitionMap'>PartitionMap</a></code>
            </td>
            <td><p>Partition map for the device. This can be left fully empty (as in default-initialized),
as long as no metadata has to be exported by the device. If any metadata is required,
it will be extracted from this map.</p>

</td>
            <td>No default</td>
        </tr><tr id="RamNandInfo.export_nand_config">
            <td><code>export_nand_config</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, export &quot;extra&quot; partition configuration as metadata.</p>

</td>
            <td>No default</td>
        </tr><tr id="RamNandInfo.export_partition_map">
            <td><code>export_partition_map</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>if true, export a boot partition map as metadata.</p>

</td>
            <td>No default</td>
        </tr><tr id="RamNandInfo.fail_after">
            <td><code>fail_after</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>If non-zero, fail after <code>fail_after</code> writes.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Class [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Class}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.nand/nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nand/nand.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Class.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Class.PARTMAP">
            <td><code>PARTMAP</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Class.FTL">
            <td><code>FTL</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Class.BBS">
            <td><code>BBS</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="Class.TEST">
            <td><code>TEST</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="Class.INTEL_FLASH_DESCRIPTOR">
            <td><code>INTEL_FLASH_DESCRIPTOR</code></td>
            <td><code>5</code></td>
            <td><p>NAND device contains an Intel flash descriptor.</p>

</td>
        </tr></table>

### NandOp [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#NandOp}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.nand/nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.nand/nand.fidl;l=23)*

<p>NOTE: The protocol can be extended with barriers to support controllers that
may issue multiple simultaneous request to the IO chips.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="NandOp.READ">
            <td><code>READ</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="NandOp.WRITE">
            <td><code>WRITE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="NandOp.ERASE">
            <td><code>ERASE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="NandOp.READ_BYTES">
            <td><code>READ_BYTES</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="NandOp.WRITE_BYTES">
            <td><code>WRITE_BYTES</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### NandOperation [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NandOperation data-text="NandOperation"}
*Defined in [fuchsia.hardware.nand/nand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.nand/nand.fidl;l=118)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="NandOperation.command">
            <td><code>command</code></td>
            <td>
                <code><a class='link' href='#NandOp'>NandOp</a></code>
            </td>
            <td><p>All Commands.</p>

</td>
        </tr><tr id="NandOperation.rw">
            <td><code>rw</code></td>
            <td>
                <code><a class='link' href='#NandReadWrite'>NandReadWrite</a></code>
            </td>
            <td><p>NAND_OP_READ, NAND_OP_WRITE.</p>

</td>
        </tr><tr id="NandOperation.erase">
            <td><code>erase</code></td>
            <td>
                <code><a class='link' href='#NandErase'>NandErase</a></code>
            </td>
            <td><p>NAND_OP_ERASE.</p>

</td>
        </tr><tr id="NandOperation.rw_bytes">
            <td><code>rw_bytes</code></td>
            <td>
                <code><a class='link' href='#NandReadWriteBytes'>NandReadWriteBytes</a></code>
            </td>
            <td><p>NAND_OP_READ_BYTES, NAND_OP_WRITE_BYTES.</p>

</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="GUID_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nand/nand.fidl;l=7">GUID_LEN</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_PARTITIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nand/ram-nand.fidl;l=8">MAX_PARTITIONS</a></td>
            <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nand/ram-nand.fidl;l=9">NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



