<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.skipblock



## **PROTOCOLS**

## SkipBlock {#SkipBlock}
*Defined in [fuchsia.hardware.skipblock/skip-block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.skipblock/skip-block.fidl;l=77)*

<p>SkipBlock is a layer on top of a raw NAND device that skips bad blocks, but provides no
higher-level processing like wear leveling.</p>
<p>Skip-block partitions are used when data needs to be accessible by the bootloader. The
bootloader doesn't understand the more advanced FTL partitions and this data isn't written
frequently enough for performance or wear-leveling to be an issue.</p>


### GetPartitionInfo {#SkipBlock.GetPartitionInfo}

<p>Returns information about the skip-block partition.</p>
<p>The block count can shrink in the event that a bad block is grown. It is
recommended to call this again after a bad block is grown.</p>


#### Request {#SkipBlock.GetPartitionInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#SkipBlock.GetPartitionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>partition_info</code></td>
            <td>
                <code><a class='link' href='#PartitionInfo'>PartitionInfo</a></code>
            </td>
        </tr></table>

### Read {#SkipBlock.Read}

<p>Reads the specified blocks into the provided vmo.</p>


#### Request {#SkipBlock.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#ReadWriteOperation'>ReadWriteOperation</a></code>
            </td>
        </tr></table>


#### Response {#SkipBlock.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Write {#SkipBlock.Write}

<p>Erases and writes the specified blocks from the provided vmo.</p>
<p>In the event that bad block is grown, the partition will shrink and
<code>bad_block_grown</code> will be set to true. Since this causes the logical to
physical block map to change, all previously written blocks at logical
addresses after the section being written should be considered corrupted,
and rewritten if applicable.</p>


#### Request {#SkipBlock.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#ReadWriteOperation'>ReadWriteOperation</a></code>
            </td>
        </tr></table>


#### Response {#SkipBlock.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>bad_block_grown</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### WriteBytes {#SkipBlock.WriteBytes}

<p>Erases and writes the specified bytes from the provided vmo. If offset
and size in <code>op</code> are not aligned to <code>block_size_bytes</code> then the driver will
first read the partitially written blocks and combine them with the
provided vmo.</p>
<p>In the event that bad block is grown, the partition will shrink and
<code>bad_block_grown</code> will be set to true. Since this causes the logical to
physical block map to change, all previously written blocks at logical
addresses after the section being written should be considered corrupted,
and rewritten if applicable.</p>


#### Request {#SkipBlock.WriteBytes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#WriteBytesOperation'>WriteBytesOperation</a></code>
            </td>
        </tr></table>


#### Response {#SkipBlock.WriteBytes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>bad_block_grown</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### WriteBytesWithoutErase {#SkipBlock.WriteBytesWithoutErase}

<p>Similar to WriteBytes except that it does not erase before writing
to a block, and it will simply abort when any error, including bad block
grown, occurs. The service is intended to be used for fine-tune optimization to reduce
NAND PE cycles.</p>
<p>It should be noted that the caller must follow the requirements of the NAND chip.
Not all chips support write-without-erase, and those that do usually require writing
only to empty pages and in order (i.e. from the LSB page to MSB page within a block)
Failure to follow these requirements is undefined behavior, and may result in unexpected
changes to the NAND even outside the given write range and crc errors that leave the
storage in an unreadable state.</p>
<p>The safe way of using this method is to first back up the data in the minimal
block range that covers the write range. If the method returns failure, fall back and
re-write the backed-up data (can be updated with the new data) to the minimal block
range using either WriteBytes or Write method.</p>


#### Request {#SkipBlock.WriteBytesWithoutErase_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#WriteBytesOperation'>WriteBytesOperation</a></code>
            </td>
        </tr></table>


#### Response {#SkipBlock.WriteBytesWithoutErase_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### PartitionInfo  {#PartitionInfo data-text="PartitionInfo"}
*Defined in [fuchsia.hardware.skipblock/skip-block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.skipblock/skip-block.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PartitionInfo.partition_guid">
            <td><code>partition_guid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td><p>Partition type GUID.</p>

</td>
            <td>No default</td>
        </tr><tr id="PartitionInfo.block_size_bytes">
            <td><code>block_size_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Describes the read/write size.</p>

</td>
            <td>No default</td>
        </tr><tr id="PartitionInfo.partition_block_count">
            <td><code>partition_block_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Describes size of partition in terms of blocks.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ReadWriteOperation [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ReadWriteOperation data-text="ReadWriteOperation"}
*Defined in [fuchsia.hardware.skipblock/skip-block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.skipblock/skip-block.fidl;l=22)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ReadWriteOperation.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Memory object describing buffer to read into or write from.</p>

</td>
            <td>No default</td>
        </tr><tr id="ReadWriteOperation.vmo_offset">
            <td><code>vmo_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>VMO offset in bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="ReadWriteOperation.block">
            <td><code>block</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Block # to begin operation from.</p>

</td>
            <td>No default</td>
        </tr><tr id="ReadWriteOperation.block_count">
            <td><code>block_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of blocks to read or write.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WriteBytesOperation [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WriteBytesOperation data-text="WriteBytesOperation"}
*Defined in [fuchsia.hardware.skipblock/skip-block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.skipblock/skip-block.fidl;l=55)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WriteBytesOperation.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Memory object describing buffer to write from.</p>

</td>
            <td>No default</td>
        </tr><tr id="WriteBytesOperation.vmo_offset">
            <td><code>vmo_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>VMO offset in bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="WriteBytesOperation.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Device offset in bytes to begin operation from.
Must be flash page aligned.</p>

</td>
            <td>No default</td>
        </tr><tr id="WriteBytesOperation.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes to write.
Must be flash page aligned.</p>

</td>
            <td>No default</td>
        </tr><tr id="WriteBytesOperation.mode">
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#WriteBytesMode'>WriteBytesMode</a></code>
            </td>
            <td><p>The write mode. This option does not affect WriteBytesWithoutErase().</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### WriteBytesMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WriteBytesMode}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.skipblock/skip-block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.skipblock/skip-block.fidl;l=33)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WriteBytesMode.READ_MODIFY_ERASE_WRITE">
            <td><code>READ_MODIFY_ERASE_WRITE</code></td>
            <td><code>1</code></td>
            <td><p>In this mode, WriteBytes() performs the following steps:</p>
<ol>
<li>Reads data from the minimum block range that covers the specified write range into a
buffer. (i.e. if 1 block contains 4 pages, then the minimum block range that covers page
range [3, 6] is block range [0, 1])</li>
<li>Updates the buffer with input write data,</li>
<li>Erase the storage in the minimum block range.</li>
<li>Write the updated buffer into the minimum block range.</li>
</ol>
<p>This mode only changes data in the specified write range on the storage, data out of the</p>

</td>
        </tr><tr id="WriteBytesMode.ERASE_WRITE">
            <td><code>ERASE_WRITE</code></td>
            <td><code>2</code></td>
            <td><p>In this mode, WriteBytes() performs the following steps:</p>
<ol>
<li>Erase the minimum block range that covers the specified write range.</li>
<li>Write new input data on the specified write range.</li>
</ol>
<p>This mode changes data in the minmum block range w.r.t the specified write range on the
storage. Storage out of the specified write range will be in an erased state and available
for write in the future.</p>

</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="GUID_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.skipblock/skip-block.fidl;l=9">GUID_LEN</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



