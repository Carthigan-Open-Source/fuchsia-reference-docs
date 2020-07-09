[TOC]

# fuchsia.hardware.goldfish


## **PROTOCOLS**

## AddressSpaceChildDriver {#AddressSpaceChildDriver}
*Defined in [fuchsia.hardware.goldfish/goldfish_address_space.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.goldfish/goldfish_address_space.fidl#75)*


### AllocateBlock {#fuchsia.hardware.goldfish/AddressSpaceChildDriver.AllocateBlock}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>paddr</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr></table>

### ClaimSharedBlock {#fuchsia.hardware.goldfish/AddressSpaceChildDriver.ClaimSharedBlock}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr></table>

### DeallocateBlock {#fuchsia.hardware.goldfish/AddressSpaceChildDriver.DeallocateBlock}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>paddr</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Ping {#fuchsia.hardware.goldfish/AddressSpaceChildDriver.Ping}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ping</code></td>
            <td>
                <code><a class='link' href='#AddressSpaceChildDriverPingMessage'>AddressSpaceChildDriverPingMessage</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>ping</code></td>
            <td>
                <code><a class='link' href='#AddressSpaceChildDriverPingMessage'>AddressSpaceChildDriverPingMessage</a></code>
            </td>
        </tr></table>

### UnclaimSharedBlock {#fuchsia.hardware.goldfish/AddressSpaceChildDriver.UnclaimSharedBlock}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## AddressSpaceDevice {#AddressSpaceDevice}
*Defined in [fuchsia.hardware.goldfish/goldfish_address_space.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.goldfish/goldfish_address_space.fidl#39)*


### OpenChildDriver {#fuchsia.hardware.goldfish/AddressSpaceDevice.OpenChildDriver}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#AddressSpaceChildDriverType'>AddressSpaceChildDriverType</a></code>
            </td>
        </tr><tr>
            <td><code>req</code></td>
            <td>
                <code>request&lt;<a class='link' href='#AddressSpaceChildDriver'>AddressSpaceChildDriver</a>&gt;</code>
            </td>
        </tr></table>



## ControlDevice {#ControlDevice}
*Defined in [fuchsia.hardware.goldfish/goldfish_control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.goldfish/goldfish_control.fidl#24)*

<p>Interface for the Goldfish control driver providing color buffers and
data buffers.</p>

### CreateBuffer {#fuchsia.hardware.goldfish/ControlDevice.CreateBuffer}

<p>Create shared data buffer. Buffer is automatically freed when
all references to <code>vmo</code> have been closed. Fails if VMO is not
associated with goldfish heap memory.</p>
<p>Returns ZX_ERR_ALREADY_EXISTS if a buffer or color buffer has
already been created for this VMO.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### CreateColorBuffer {#fuchsia.hardware.goldfish/ControlDevice.CreateColorBuffer}

<p>Create shared color buffer. Color buffer is automatically freed when
all references to <code>vmo</code> have been closed. Fails if VMO is not
associated with goldfish heap memory.</p>
<p>Returns ZX_ERR_ALREADY_EXISTS if a buffer or color buffer has
already been created for this VMO.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#ColorBufferFormatType'>ColorBufferFormatType</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetBufferHandle {#fuchsia.hardware.goldfish/ControlDevice.GetBufferHandle}

<p>Get a buffer handle for VMO and the type of the handle.
Fails if VMO is not associated with neither a color buffer nor a buffer.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#BufferHandleType'>BufferHandleType</a></code>
            </td>
        </tr></table>

### GetColorBuffer {#fuchsia.hardware.goldfish/ControlDevice.GetColorBuffer}

<p>Get color buffer for VMO. Fails if VMO is not associated with a color
buffer.</p>
<p>This method is deprecated. Please use |GetBufferHandle| instead.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

## Pipe {#Pipe}
*Defined in [fuchsia.hardware.goldfish/goldfish_pipe.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.goldfish/goldfish_pipe.fidl#32)*


### DoCall {#fuchsia.hardware.goldfish/Pipe.DoCall}

<p>Writes count bytes from the IO buffer at specified write
offset. Blocks if pipe device is not writable. Subsequently reads
read_count bytes into the IO buffer at specified read offset.
Returns <code>ZX_ERR_SHOULD_WAIT</code> if pipe device is not readable.</p>
<p>The name &quot;DoCall&quot; (instead of &quot;Call&quot;) is to avoid collision with LLCPP
generated code &quot;class Call&quot; (generated per protocol).  We don't want
this method attempting to compile as if it were a constructor.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>read_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>read_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>actual</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetBuffer {#fuchsia.hardware.goldfish/Pipe.GetBuffer}

<p>Acquire VMO for IO buffer. Can be called multiple times. Each call
returns a new handle to the VMO.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr></table>

### Read {#fuchsia.hardware.goldfish/Pipe.Read}

<p>Attempt to read up to count bytes into IO buffer at specified offset.
Returns <code>ZX_ERR_SHOULD_WAIT</code> if pipe device is not readable.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>actual</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### SetBufferSize {#fuchsia.hardware.goldfish/Pipe.SetBufferSize}

<p>Request new IO buffer size. Can fail if out of memory. Discards
contents of existing buffer on success. Leaves existing buffer
intact on failure.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetEvent {#fuchsia.hardware.goldfish/Pipe.SetEvent}

<p>Set event used to signal device state. Discards existing event
after having transferred device state to the new event.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



### Write {#fuchsia.hardware.goldfish/Pipe.Write}

<p>Writes up to count bytes from the IO buffer at specified offset.
Returns <code>ZX_ERR_SHOULD_WAIT</code> if pipe device is not writable.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>res</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>actual</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## PipeDevice {#PipeDevice}
*Defined in [fuchsia.hardware.goldfish/goldfish_pipe.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.goldfish/goldfish_pipe.fidl#23)*

<p>Interface for the Goldfish pipe driver.</p>

### OpenPipe {#fuchsia.hardware.goldfish/PipeDevice.OpenPipe}

<p>Open pipe. A protocol request <code>pipe_request</code> provides an interface
to the pipe. Multiple pipes can be opened for a single device.
Closing the device connection will also close all pipe connections.
TODO(DX-1766): Unify <code>device</code> and <code>pipe</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pipe_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Pipe'>Pipe</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### AddressSpaceChildDriverPingMessage {#AddressSpaceChildDriverPingMessage}
*Defined in [fuchsia.hardware.goldfish/goldfish_address_space.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.goldfish/goldfish_address_space.fidl#64)*

<p>After opening the child driver, the client and hardware communicate via a
child driver-specific protocol, with notifications driven by
Ping(), each of which writes and reads messages to the hardware
that follow this AddressSpaceChildDriverPingMessage struct.
Each child driver type will have its own semantics for each field.
It's common for child drivers to refer to offset/size plus a metadata
field. We also provide extra data fields for other use cases in
particular child drivers.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>metadata</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>data0</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>data1</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>data2</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>data3</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AddressSpaceChildDriverType {#AddressSpaceChildDriverType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.goldfish/goldfish_address_space.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.goldfish/goldfish_address_space.fidl#11)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>DEFAULT</code></td>
            <td><code>0</code></td>
            <td><p>The DEFAULT child driver type is for graphics.</p>
</td>
        </tr></table>

### BufferHandleType {#BufferHandleType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.goldfish/goldfish_control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.goldfish/goldfish_control.fidl#9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>INVALID</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>BUFFER</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>COLOR_BUFFER</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### ColorBufferFormatType {#ColorBufferFormatType}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.goldfish/goldfish_control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.goldfish/goldfish_control.fidl#16)*

<p>Color buffer formats.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>RGBA</code></td>
            <td><code>6408</code></td>
            <td></td>
        </tr><tr>
            <td><code>BGRA</code></td>
            <td><code>32993</code></td>
            <td></td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="SIGNAL_HANGUP">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.goldfish/goldfish_pipe.fidl#19">SIGNAL_HANGUP</a></td>
            <td>
                    <code>67108864</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that will be active on event handle if the device has been
disconnected.</p>
</td>
        </tr>
    <tr id="SIGNAL_READABLE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.goldfish/goldfish_pipe.fidl#11">SIGNAL_READABLE</a></td>
            <td>
                    <code>16777216</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that will be active on event handle if the Read() method
will return data.</p>
</td>
        </tr>
    <tr id="SIGNAL_WRITABLE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.goldfish/goldfish_pipe.fidl#15">SIGNAL_WRITABLE</a></td>
            <td>
                    <code>33554432</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal that will be active on event handle if the Write() method
will accept data.</p>
</td>
        </tr>
    
</table>



