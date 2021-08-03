<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.goldfish.pipe



## **PROTOCOLS**

## GoldfishPipe {#GoldfishPipe}
*Defined in [fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl;l=67)*

<p>This interface can be used to establish a goldfish pipe connection. The
client is responsible for managing the command structure associated with
the pipe and should issue a 'close' command before destroying a previously
opened pipe. Failure to do so may result in host side resources that are
not cleaned up properly.</p>


### ConnectSysmem {#GoldfishPipe.ConnectSysmem}

<p>Create a sysmem connection - used to implement fuchsia.hardware.sysmem.</p>


#### Request {#GoldfishPipe.ConnectSysmem_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>connection</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#GoldfishPipe.ConnectSysmem_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Create {#GoldfishPipe.Create}

<p>Create a new pipe connection. The |id| identifies the pipe and must be
used for all subsequent commands. The memory that will be used as
command structure is returned in |vmo|.</p>


#### Request {#GoldfishPipe.Create_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#GoldfishPipe.Create_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>

### Destroy {#GoldfishPipe.Destroy}

<p>Destroy a previously created pipe connection.</p>


#### Request {#GoldfishPipe.Destroy_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### Exec {#GoldfishPipe.Exec}

<p>Execute pipe command stored in associated command structure.</p>


#### Request {#GoldfishPipe.Exec_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### GetBti {#GoldfishPipe.GetBti}

<p>Get BTI that can be used create IO buffers for read/write commands.</p>


#### Request {#GoldfishPipe.GetBti_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#GoldfishPipe.GetBti_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>bti</code></td>
            <td>
                <code>handle&lt;bti&gt;</code>
            </td>
        </tr></table>

### Open {#GoldfishPipe.Open}

<p>Open pipe connection. This must be called before any other
commands are issued and will cause the physical address of the
command structure to be a associated with the pipe. The command
structure must contain {.cmd = OPEN, .id = id} at the time this
request is issued.</p>


#### Request {#GoldfishPipe.Open_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### RegisterSysmemHeap {#GoldfishPipe.RegisterSysmemHeap}

<p>Register a sysmem heap.</p>


#### Request {#GoldfishPipe.RegisterSysmemHeap_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>heap</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>connection</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#GoldfishPipe.RegisterSysmemHeap_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetEvent {#GoldfishPipe.SetEvent}

<p>Set event used to signal device state. Discards existing event
after having transferred device state to the new event, if event
exists.</p>
<p>Return error states from <code>zx_object_wait_one</code> and <code>zx_object_signal</code>
if existing events on <code>pipe_event</code> cannot be transferred to the call.
Otherwise returns <code>ZX_OK</code>.</p>


#### Request {#GoldfishPipe.SetEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>pipe_event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>


#### Response {#GoldfishPipe.SetEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### PipeCmdBuffer  {#PipeCmdBuffer data-text="PipeCmdBuffer"}
*Defined in [fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl;l=52)*

<p>Pipe command structure used for all commands.
Note: This structure is known to both the virtual device and driver.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PipeCmdBuffer.cmd">
            <td><code>cmd</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PipeCmdBuffer.id">
            <td><code>id</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PipeCmdBuffer.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PipeCmdBuffer.reserved">
            <td><code>reserved</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PipeCmdBuffer.rw_params">
            <td><code>rw_params</code></td>
            <td>
                <code><a class='link' href='#PipeCmdReadWriteParams'>PipeCmdReadWriteParams</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PipeCmdReadWriteParams  {#PipeCmdReadWriteParams data-text="PipeCmdReadWriteParams"}
*Defined in [fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl;l=41)*

<p>Additional command parameters used for read/write commands.
Note: This structure is known to both the virtual device and driver.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PipeCmdReadWriteParams.buffers_count">
            <td><code>buffers_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PipeCmdReadWriteParams.consumed_size">
            <td><code>consumed_size</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PipeCmdReadWriteParams.ptrs">
            <td><code>ptrs</code></td>
            <td>
                <code>uint64[336]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PipeCmdReadWriteParams.sizes">
            <td><code>sizes</code></td>
            <td>
                <code>uint32[336]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PipeCmdReadWriteParams.read_index">
            <td><code>read_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### PipeCmdCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PipeCmdCode}
Type: <code>int32</code>

*Defined in [fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl;l=12)*

<p>Codes for supported pipe commands.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PipeCmdCode.OPEN">
            <td><code>OPEN</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="PipeCmdCode.CLOSE">
            <td><code>CLOSE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="PipeCmdCode.POLL">
            <td><code>POLL</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="PipeCmdCode.WRITE">
            <td><code>WRITE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="PipeCmdCode.WAKE_ON_WRITE">
            <td><code>WAKE_ON_WRITE</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="PipeCmdCode.READ">
            <td><code>READ</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="PipeCmdCode.WAKE_ON_READ">
            <td><code>WAKE_ON_READ</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="PipeCmdCode.CALL">
            <td><code>CALL</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr></table>

### PipeError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PipeError}
Type: <code>int32</code>

*Defined in [fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl;l=31)*

<p>Pipe command errors. 0 is success.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PipeError.INVAL">
            <td><code>INVAL</code></td>
            <td><code>-1</code></td>
            <td>
</td>
        </tr><tr id="PipeError.AGAIN">
            <td><code>AGAIN</code></td>
            <td><code>-2</code></td>
            <td>
</td>
        </tr><tr id="PipeError.NOMEM">
            <td><code>NOMEM</code></td>
            <td><code>-3</code></td>
            <td>
</td>
        </tr><tr id="PipeError.IO">
            <td><code>IO</code></td>
            <td><code>-4</code></td>
            <td>
</td>
        </tr></table>

### PipeWakeFlag [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PipeWakeFlag}
Type: <code>int32</code>

*Defined in [fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl;l=24)*

<p>Pipe device wake flags.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PipeWakeFlag.CLOSED">
            <td><code>CLOSED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="PipeWakeFlag.READ">
            <td><code>READ</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="PipeWakeFlag.WRITE">
            <td><code>WRITE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_BUFFERS_PER_COMMAND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.goldfish.pipe/goldfish-pipe.fidl;l=9">MAX_BUFFERS_PER_COMMAND</a></td>
            <td>
                    <code>336</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of buffers that can be used for read/write commands.</p>

</td>
        </tr>
    
</table>



