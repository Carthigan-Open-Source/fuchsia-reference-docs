[TOC]

# fuchsia.hardware.skipblock


## **PROTOCOLS**

## SkipBlock {#SkipBlock}
*Defined in [fuchsia.hardware.skipblock/skip-block.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.skipblock/skip-block.fidl#52)*

<p>SkipBlock is a layer on top of a raw NAND device that skips bad blocks, but provides no
higher-level processing like wear leveling.</p>
<p>Skip-block partitions are used when data needs to be accessible by the bootloader. The
bootloader doesn't understand the more advanced FTL partitions and this data isn't written
frequently enough for performance or wear-leveling to be an issue.</p>

### GetPartitionInfo {#GetPartitionInfo}

<p>Returns information about the skip-block partition.</p>
<p>The block count can shrink in the event that a bad block is grown. It is
recommended to call this again after a bad block is grown.</p>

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
        </tr><tr>
            <td><code>partition_info</code></td>
            <td>
                <code><a class='link' href='#PartitionInfo'>PartitionInfo</a></code>
            </td>
        </tr></table>

### Read {#Read}

<p>Reads the specified blocks into the provided vmo.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#ReadWriteOperation'>ReadWriteOperation</a></code>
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
        </tr></table>

### Write {#Write}

<p>Erases and writes the specified blocks from the provided vmo.</p>
<p>In the event that bad block is grown, the partition will shrink and
<code>bad_block_grown</code> will be set to true. Since this causes the logical to
physical block map to change, all previously written blocks at logical
addresses after the section being written should be considered corrupted,
and rewritten if applicable.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#ReadWriteOperation'>ReadWriteOperation</a></code>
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
            <td><code>bad_block_grown</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### WriteBytes {#WriteBytes}

<p>Erases and writes the specified bytes from the provided vmo. If offset
and size in <code>op</code> are not aligned to <code>block_size_bytes</code> then the driver will
first read the partitially written blocks and combine them with the
provided vmo.</p>
<p>In the event that bad block is grown, the partition will shrink and
<code>bad_block_grown</code> will be set to true. Since this causes the logical to
physical block map to change, all previously written blocks at logical
addresses after the section being written should be considered corrupted,
and rewritten if applicable.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#WriteBytesOperation'>WriteBytesOperation</a></code>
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
            <td><code>bad_block_grown</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### WriteBytesWithoutErase {#WriteBytesWithoutErase}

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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#WriteBytesOperation'>WriteBytesOperation</a></code>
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
        </tr></table>



## **STRUCTS**

### PartitionInfo {#PartitionInfo}
*Defined in [fuchsia.hardware.skipblock/skip-block.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.skipblock/skip-block.fidl#12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>partition_guid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td><p>Partition type GUID.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>block_size_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Describes the read/write size.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>partition_block_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Describes size of partition in terms of blocks.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ReadWriteOperation {#ReadWriteOperation}
*Defined in [fuchsia.hardware.skipblock/skip-block.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.skipblock/skip-block.fidl#21)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Memory object describing buffer to read into or write from.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>vmo_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>VMO offset in bytes.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>block</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Block # to begin operation from.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>block_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of blocks to read or write.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WriteBytesOperation {#WriteBytesOperation}
*Defined in [fuchsia.hardware.skipblock/skip-block.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.skipblock/skip-block.fidl#32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Memory object describing buffer to write from.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>vmo_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>VMO offset in bytes.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Device offset in bytes to begin operation from.
Must be flash page aligned.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes to write.
Must be flash page aligned.</p>
</td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="GUID_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.skipblock/skip-block.fidl#10">GUID_LEN</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



