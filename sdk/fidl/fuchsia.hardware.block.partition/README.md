<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.block.partition



## **PROTOCOLS**

## BlockPartition {#BlockPartition}
*Defined in [fuchsia.hardware.block.partition/partition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block.partition/partition.fidl;l=29)*



### GetGuid {#BlockPartition.GetGuid}

<p>Get a GUID of the partition (if one exists).</p>


#### Request {#BlockPartition.GetGuid_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>guid_type</code></td>
            <td>
                <code><a class='link' href='#GUIDType'>GUIDType</a></code>
            </td>
        </tr></table>


#### Response {#BlockPartition.GetGuid_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='#GUID'>GUID</a></code>
            </td>
        </tr></table>

### GetName {#BlockPartition.GetName}

<p>Get the name of the partition (if one exists).</p>


#### Request {#BlockPartition.GetName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BlockPartition.GetName_Response}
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
                <code>string[128]?</code>
            </td>
        </tr></table>

## Partition {#Partition}
*Defined in [fuchsia.hardware.block.partition/partition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.partition/partition.fidl;l=21)*

<p>Partition describes a region of one or more block devices, labelled
with distinguishing identifiers.</p>


### AttachVmo {#Partition.AttachVmo}

<p>Attaches a VMO to the currently running FIFO server.</p>


#### Request {#Partition.AttachVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response {#Partition.AttachVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>vmoid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block/'>fuchsia.hardware.block</a>/<a class='link' href='../fuchsia.hardware.block/#VmoId'>VmoId</a>?</code>
            </td>
        </tr></table>

### CloseFifo {#Partition.CloseFifo}

<p>Shuts down the fifo server, waiting for it to be ready to be started again.</p>
<p>When this method returns, a client may safely invoke GetFifo to acquire
a new connection to the block server, without being told that a server
is already serving requests on a different fifo.</p>
<p>If, instead of invoking &quot;CloseFifo&quot;, a client merely closes their fifo,
the server automatically cleans up all resources anyway. In this case,
however, the client will have no guarantee that the next invocation of
&quot;GetFifo&quot; will return a connection successfully.</p>


#### Request {#Partition.CloseFifo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Partition.CloseFifo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetFifo {#Partition.GetFifo}

<p>Sets up a FIFO-based server on the block device; acquire the handle to it.</p>


#### Request {#Partition.GetFifo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Partition.GetFifo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>fifo</code></td>
            <td>
                <code>handle&lt;fifo&gt;?</code>
            </td>
        </tr></table>

### GetInfo {#Partition.GetInfo}

<p>Get information about the underlying block device.</p>


#### Request {#Partition.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Partition.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block/'>fuchsia.hardware.block</a>/<a class='link' href='../fuchsia.hardware.block/#BlockInfo'>BlockInfo</a>?</code>
            </td>
        </tr></table>

### GetInstanceGuid {#Partition.GetInstanceGuid}

<p>Gets the instance GUID of the partition (if one exists).
If the partition has no instance GUID, ZX_ERR_NOT_SUPPORTED is returned.</p>


#### Request {#Partition.GetInstanceGuid_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Partition.GetInstanceGuid_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='#GUID'>GUID</a>?</code>
            </td>
        </tr></table>

### GetName {#Partition.GetName}

<p>Gets the name of the partition (if one exists).
If the partition has no name, ZX_ERR_NOT_SUPPORTED is returned.</p>


#### Request {#Partition.GetName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Partition.GetName_Response}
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
                <code>string[128]?</code>
            </td>
        </tr></table>

### GetStats {#Partition.GetStats}

<p>Returns stats about the block device on the provided buffer and optionally
clears the counters.</p>


#### Request {#Partition.GetStats_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clear</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Partition.GetStats_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.block/'>fuchsia.hardware.block</a>/<a class='link' href='../fuchsia.hardware.block/#BlockStats'>BlockStats</a>?</code>
            </td>
        </tr></table>

### GetTypeGuid {#Partition.GetTypeGuid}

<p>Gets the type GUID of the partition (if one exists).
If the partition has no type GUID, ZX_ERR_NOT_SUPPORTED is returned.</p>


#### Request {#Partition.GetTypeGuid_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Partition.GetTypeGuid_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>guid</code></td>
            <td>
                <code><a class='link' href='#GUID'>GUID</a>?</code>
            </td>
        </tr></table>

### RebindDevice {#Partition.RebindDevice}

<p>Rebinds the block device (if supported).</p>
<p>WARNING: This is only added for parity with block device ioctls;
this is going to move into the device FIDL API.</p>


#### Request {#Partition.RebindDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Partition.RebindDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### GUID  {#GUID data-text="GUID"}
*Defined in [fuchsia.hardware.block.partition/partition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block.partition/partition.fidl;l=15)*

<p>A Globally Unique Identifier (GUID) used to distinguish partitions.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GUID.data1">
            <td><code>data1</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="GUID.data2">
            <td><code>data2</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="GUID.data3">
            <td><code>data3</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="GUID.data4">
            <td><code>data4</code></td>
            <td>
                <code>uint8[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### GUID  {#GUID data-text="GUID"}
*Defined in [fuchsia.hardware.block.partition/partition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.partition/partition.fidl;l=14)*

<p>A Globally Unique IDentifier, which may be utilized to identify
a partition.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GUID.value">
            <td><code>value</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### GUIDType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#GUIDType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.block.partition/partition.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block.partition/partition.fidl;l=22)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="GUIDType.TYPE">
            <td><code>TYPE</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="GUIDType.INSTANCE">
            <td><code>INSTANCE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="GUID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block.partition/partition.fidl;l=9">GUID_LENGTH</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The length of a GUID, in bytes.</p>

</td>
        </tr>
    <tr id="GUID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.partition/partition.fidl;l=8">GUID_LENGTH</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_PARTITION_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.block.partition/partition.fidl;l=12">MAX_PARTITION_NAME_LENGTH</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of a partition entry name, in bytes.</p>

</td>
        </tr>
    <tr id="NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.partition/partition.fidl;l=9">NAME_LENGTH</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



