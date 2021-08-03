<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.i2c



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.i2c/i2c.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c/i2c.fidl;l=61)*



### SubordinateTransfer {#Device.SubordinateTransfer}

<p>Send and receive data on the I2C device.</p>


#### Request {#Device.SubordinateTransfer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>in</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
            </td>
        </tr></table>


#### Response {#Device.SubordinateTransfer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>out</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8196]</code>
            </td>
        </tr></table>

## Device2 {#Device2}
*Defined in [fuchsia.hardware.i2c/i2c.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c/i2c.fidl;l=73)*



### Transfer {#Device2.Transfer}

<p>Write and read segments of data for a particular I2C device.</p>
<p>The <code>segments_is_write</code> vector specifies the type (write or read) of each segment.
The <code>write_segments_data</code> vector of segments specifies the data to write for each write
segment. Each segment itself is a vector of uint8s, so <code>write_segments_data</code> is a vector of
vectors of uint8s.
The <code>read_segments_length</code> vector specifies the length of the read segments.
If there is no error, <code>read_segments_data</code> returns a vector of segments, with each segment
data itself returned in vectors.</p>
<p>For a simple I2C read, for instance 2 bytes write followed by one byte read,
<code>segments_is_write</code> would be a vector with 2 elements: true, false and
<code>write_segments_data</code> would be a vector with 1 element including the 2 bytes address of the
read. Upon success <code>read_segments_data</code> would return a vector with one element, the byte
read.</p>


#### Request {#Device2.Transfer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>segments_is_write</code></td>
            <td>
                <code>vector&lt;bool&gt;[8]</code>
            </td>
        </tr><tr>
            <td><code>write_segments_data</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;[8]</code>
            </td>
        </tr><tr>
            <td><code>read_segments_length</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
        </tr></table>


#### Response {#Device2.Transfer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device2_Transfer_Result'>Device2_Transfer_Result</a></code>
            </td>
        </tr></table>

## I2c {#I2c}
*Defined in [fuchsia.hardware.i2c/i2c.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.i2c/i2c.fidl;l=23)*



### GetInterrupt {#I2c.GetInterrupt}



#### Request {#I2c.GetInterrupt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#I2c.GetInterrupt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
        </tr></table>

### GetMaxTransferSize {#I2c.GetMaxTransferSize}

<p>Returns the maximum transfer size for read and write operations on the channel.</p>


#### Request {#I2c.GetMaxTransferSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#I2c.GetMaxTransferSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### Transact {#I2c.Transact}

<p>Writes and reads data on an i2c channel. Up to I2C_MAX_RW_OPS operations can be passed in
with a maximum of I2C_MAX_TOTAL_TRANSFER total bytes transfered.
For write ops, i2c_op_t.data points to data to write.  The data to write does not need to be
kept alive after this call.  For read ops, i2c_op_t.data is ignored.  Any combination of
reads and writes can be specified.  At least the last op must have the stop flag set.
The results of the operations are returned asynchronously via the transact_cb.
The cookie parameter can be used to pass your own private data to the transact_cb callback.</p>


#### Request {#I2c.Transact_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>op</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#I2cOp'>I2cOp</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#I2c.Transact_Response}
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
                <code>vector&lt;<a class='link' href='#I2cOp'>I2cOp</a>&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### Device2_Transfer_Response  {#Device2_Transfer_Response data-text="Device2_Transfer_Response"}
*Defined in [fuchsia.hardware.i2c/i2c.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c/i2c.fidl;l=93)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device2_Transfer_Response.read_segments_data">
            <td><code>read_segments_data</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### I2cOp  {#I2cOp data-text="I2cOp"}
*Defined in [fuchsia.hardware.i2c/i2c.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.i2c/i2c.fidl;l=13)*

<p>See <code>Transact</code> below for usage.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="I2cOp.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="I2cOp.is_read">
            <td><code>is_read</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="I2cOp.stop">
            <td><code>stop</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Segment  {#Segment data-text="Segment"}
*Defined in [fuchsia.hardware.i2c/i2c.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c/i2c.fidl;l=55)*

<p>Segment header for a serialized SubordinateTransfer.
TODO(fxbug.dev/32864): Avoid requiring serialization and have SubordinateTransfer take an argument of
<code>vector&lt;Segment&gt;:MAX_SEGMENTS</code> instead once we have better support in the C bindings or for C++.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Segment.type">
            <td><code>type</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Segment.len">
            <td><code>len</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### SegmentType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SegmentType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.i2c/i2c.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c/i2c.fidl;l=11)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SegmentType.END">
            <td><code>END</code></td>
            <td><code>1</code></td>
            <td><p>Flags the end of a serialized list of segments.</p>

</td>
        </tr><tr id="SegmentType.READ">
            <td><code>READ</code></td>
            <td><code>2</code></td>
            <td><p>Segment to be read from the I2C device.</p>

</td>
        </tr><tr id="SegmentType.WRITE">
            <td><code>WRITE</code></td>
            <td><code>3</code></td>
            <td><p>Segment to be written to the I2C device.</p>

</td>
        </tr></table>



## **TABLES**

### I2CBusMetadata  {#I2CBusMetadata data-text="I2CBusMetadata"}


*Defined in [fuchsia.hardware.i2c/i2c.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c/i2c.fidl;l=47)*

<p>Passed to the i2c driver in metadata as DEVICE_METADATA_I2C_CHANNELS.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="I2CBusMetadata.channels">
            <td>1</td>
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#I2CChannel'>I2CChannel</a>&gt;[128]</code>
            </td>
            <td>
</td>
        </tr></table>

### I2CChannel  {#I2CChannel data-text="I2CChannel"}


*Defined in [fuchsia.hardware.i2c/i2c.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c/i2c.fidl;l=21)*

<p>Used to inform the i2c driver about an attached i2c device.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="I2CChannel.bus_id">
            <td>1</td>
            <td><code>bus_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>ID of the bus that this device is on.</p>

</td>
        </tr><tr id="I2CChannel.address">
            <td>2</td>
            <td><code>address</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Adress of the device.</p>

</td>
        </tr><tr id="I2CChannel.i2c_class">
            <td>3</td>
            <td><code>i2c_class</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Class of the device.
TODO(fxbug.dev/78198): remove this once x86 uses ACPI properly.</p>

</td>
        </tr><tr id="I2CChannel.vid">
            <td>4</td>
            <td><code>vid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Vendor ID. Used when binding via platform bus device IDs.</p>

</td>
        </tr><tr id="I2CChannel.pid">
            <td>5</td>
            <td><code>pid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Product ID. Used when binding via platform bus device IDs.</p>

</td>
        </tr><tr id="I2CChannel.did">
            <td>6</td>
            <td><code>did</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Device ID. Used when binding via platform bus device IDs.</p>

</td>
        </tr><tr id="I2CChannel.is_bus_controller">
            <td>7</td>
            <td><code>is_bus_controller</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Are we in charge of the bus?</p>

</td>
        </tr><tr id="I2CChannel.is_ten_bit">
            <td>8</td>
            <td><code>is_ten_bit</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Is this device using 10-bit addressing mode (if false, use 7-bit).</p>

</td>
        </tr><tr id="I2CChannel.bus_speed">
            <td>9</td>
            <td><code>bus_speed</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Speed of the bus.</p>

</td>
        </tr></table>



## **UNIONS**

### Device2_Transfer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device2_Transfer_Result data-text="Device2_Transfer_Result"}
*Defined in [fuchsia.hardware.i2c/i2c.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c/i2c.fidl;l=93)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device2_Transfer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device2_Transfer_Response'>Device2_Transfer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device2_Transfer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="I2C_10_BIT_ADDR_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.i2c/i2c.fidl;l=8">I2C_10_BIT_ADDR_MASK</a></td>
            <td>
                    <code>61440</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="I2C_MAX_RW_OPS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.i2c/i2c.fidl;l=9">I2C_MAX_RW_OPS</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="I2C_MAX_TOTAL_TRANSFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.i2c/i2c.fidl;l=10">I2C_MAX_TOTAL_TRANSFER</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_COUNT_SEGMENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c/i2c.fidl;l=9">MAX_COUNT_SEGMENTS</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_I2C_CHANNEL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c/i2c.fidl;l=10">MAX_I2C_CHANNEL</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_TRANSFER_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c/i2c.fidl;l=8">MAX_TRANSFER_SIZE</a></td>
            <td>
                    <code>8196</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



