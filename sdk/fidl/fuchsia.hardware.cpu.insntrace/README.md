<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.cpu.insntrace



## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=82)*



### AllocateBuffer {#Controller.AllocateBuffer}

<p>Allocate a trace buffer.
When tracing cpus, buffers are auto-assigned to cpus: the resulting
trace buffer descriptor is the number of the cpu using the buffer.</p>


#### Request {#Controller.AllocateBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#BufferConfig'>BufferConfig</a></code>
            </td>
        </tr></table>


#### Response {#Controller.AllocateBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_AllocateBuffer_Result'>Controller_AllocateBuffer_Result</a></code>
            </td>
        </tr></table>

### AssignThreadBuffer {#Controller.AssignThreadBuffer}

<p>Assign a buffer to a thread.</p>


#### Request {#Controller.AssignThreadBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>descriptor</code></td>
            <td>
                <code><a class='link' href='#BufferDescriptor'>BufferDescriptor</a></code>
            </td>
        </tr><tr>
            <td><code>thread</code></td>
            <td>
                <code>handle&lt;thread&gt;</code>
            </td>
        </tr></table>


#### Response {#Controller.AssignThreadBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_AssignThreadBuffer_Result'>Controller_AssignThreadBuffer_Result</a></code>
            </td>
        </tr></table>

### FreeBuffer {#Controller.FreeBuffer}

<p>Free a previously allocated trace buffer.</p>


#### Request {#Controller.FreeBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>descriptor</code></td>
            <td>
                <code><a class='link' href='#BufferDescriptor'>BufferDescriptor</a></code>
            </td>
        </tr></table>


#### Response {#Controller.FreeBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### GetAllocation {#Controller.GetAllocation}

<p>Return the trace allocation configuration.</p>


#### Request {#Controller.GetAllocation_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.GetAllocation_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>allocation</code></td>
            <td>
                <code><a class='link' href='#Allocation'>Allocation</a>?</code>
            </td>
        </tr></table>

### GetBufferConfig {#Controller.GetBufferConfig}

<p>Fetch a buffer's configuration.</p>


#### Request {#Controller.GetBufferConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>descriptor</code></td>
            <td>
                <code><a class='link' href='#BufferDescriptor'>BufferDescriptor</a></code>
            </td>
        </tr></table>


#### Response {#Controller.GetBufferConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#BufferConfig'>BufferConfig</a>?</code>
            </td>
        </tr></table>

### GetBufferState {#Controller.GetBufferState}

<p>Fetch runtime information about a buffer.</p>


#### Request {#Controller.GetBufferState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>descriptor</code></td>
            <td>
                <code><a class='link' href='#BufferDescriptor'>BufferDescriptor</a></code>
            </td>
        </tr></table>


#### Response {#Controller.GetBufferState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#BufferState'>BufferState</a>?</code>
            </td>
        </tr></table>

### GetChunkHandle {#Controller.GetChunkHandle}

<p>Fetch the handle of a chunk of a trace buffer.</p>


#### Request {#Controller.GetChunkHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>descriptor</code></td>
            <td>
                <code><a class='link' href='#BufferDescriptor'>BufferDescriptor</a></code>
            </td>
        </tr><tr>
            <td><code>chunk_num</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Controller.GetChunkHandle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr></table>

### Initialize {#Controller.Initialize}

<p>Initialize the trace.
This does not include allocating space for the trace buffers, that is
done later by <code>AllocateBuffer()</code>.</p>


#### Request {#Controller.Initialize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>allocation</code></td>
            <td>
                <code><a class='link' href='#Allocation'>Allocation</a></code>
            </td>
        </tr></table>


#### Response {#Controller.Initialize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_Initialize_Result'>Controller_Initialize_Result</a></code>
            </td>
        </tr></table>

### ReleaseThreadBuffer {#Controller.ReleaseThreadBuffer}

<p>Release a previously assigned buffer from a thread.</p>


#### Request {#Controller.ReleaseThreadBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>descriptor</code></td>
            <td>
                <code><a class='link' href='#BufferDescriptor'>BufferDescriptor</a></code>
            </td>
        </tr><tr>
            <td><code>thread</code></td>
            <td>
                <code>handle&lt;thread&gt;</code>
            </td>
        </tr></table>


#### Response {#Controller.ReleaseThreadBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_ReleaseThreadBuffer_Result'>Controller_ReleaseThreadBuffer_Result</a></code>
            </td>
        </tr></table>

### Start {#Controller.Start}

<p>Start tracing.
Must be called after <code>Initialize()</code> + <code>AllocateBuffer()</code>,
with tracing off.</p>


#### Request {#Controller.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.Start_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Stop {#Controller.Stop}

<p>Stop tracing.
May be called any time after <code>Allocate()</code> has been called and before
<code>Free()</code>. If called at other times the call is ignored.
May be called multiple times.</p>


#### Request {#Controller.Stop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Terminate {#Controller.Terminate}

<p>Free all trace buffers and any other resources allocated for the trace.
This is also done when the connection is closed (as well as stopping
the trace).
May be called multiple times.
This can only fail when tracing in THREAD mode where tracing is
terminated differently, in which case the error is <code>ZX_ERR_BAD_STATE</code>.</p>


#### Request {#Controller.Terminate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Controller.Terminate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_Terminate_Result'>Controller_Terminate_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AddressRange  {#AddressRange data-text="AddressRange"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=39)*

<p>An address range, as [start,end].</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddressRange.start">
            <td><code>start</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AddressRange.end">
            <td><code>end</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Allocation  {#Allocation data-text="Allocation"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=26)*

<p>The allocation configuration of a trace.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Allocation.mode">
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#Mode'>Mode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Allocation.num_traces">
            <td><code>num_traces</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BufferConfig  {#BufferConfig data-text="BufferConfig"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=45)*

<p>A buffer's configuration.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BufferConfig.num_chunks">
            <td><code>num_chunks</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>A &quot;buffer&quot; is made up of <code>num_chunks</code> chunks with each chunk having
size <code>1&lt;&lt;chunk_order</code> pages.</p>

</td>
            <td>No default</td>
        </tr><tr id="BufferConfig.chunk_order">
            <td><code>chunk_order</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>log2 of the number of pages</p>

</td>
            <td>No default</td>
        </tr><tr id="BufferConfig.is_circular">
            <td><code>is_circular</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true then use circular buffering.</p>

</td>
            <td>No default</td>
        </tr><tr id="BufferConfig.ctl">
            <td><code>ctl</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The value of the control register.</p>

</td>
            <td>No default</td>
        </tr><tr id="BufferConfig.address_space_match">
            <td><code>address_space_match</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>If non-zero then the address space of the instruction must match in
order for the instruction to be traced. On x86 architectures the
address space is specified by CR3.</p>

</td>
            <td>No default</td>
        </tr><tr id="BufferConfig.address_range_0">
            <td><code>address_range_0</code></td>
            <td>
                <code><a class='link' href='#AddressRange'>AddressRange</a></code>
            </td>
            <td><p>If non-zero, tracing is restricted to these address ranges.
TODO(dje): There's only two, and vectors don't currently work here,
so spell these out individually</p>

</td>
            <td>No default</td>
        </tr><tr id="BufferConfig.address_range_1">
            <td><code>address_range_1</code></td>
            <td>
                <code><a class='link' href='#AddressRange'>AddressRange</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BufferState  {#BufferState data-text="BufferState"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=72)*

<p>A buffer's runtime state.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BufferState.capture_end">
            <td><code>capture_end</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>This is the offset in the buffer where tracing stopped (treating all
buffers as one large one). If using a circular buffer then all of the
buffer may contain data, there's no current way to know if tracing
wrapped without scanning records.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Controller_AllocateBuffer_Response  {#Controller_AllocateBuffer_Response data-text="Controller_AllocateBuffer_Response"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=109)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_AllocateBuffer_Response.descriptor">
            <td><code>descriptor</code></td>
            <td>
                <code><a class='link' href='#BufferDescriptor'>BufferDescriptor</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_AssignThreadBuffer_Response  {#Controller_AssignThreadBuffer_Response data-text="Controller_AssignThreadBuffer_Response"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=117)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_Initialize_Response  {#Controller_Initialize_Response data-text="Controller_Initialize_Response"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=88)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_ReleaseThreadBuffer_Response  {#Controller_ReleaseThreadBuffer_Response data-text="Controller_ReleaseThreadBuffer_Response"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=123)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_Terminate_Response  {#Controller_Terminate_Response data-text="Controller_Terminate_Response"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=97)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### Mode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Mode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=18)*

<p>Tracing modes</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Mode.CPU">
            <td><code>CPU</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Mode.THREAD">
            <td><code>THREAD</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### Controller_AllocateBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_AllocateBuffer_Result data-text="Controller_AllocateBuffer_Result"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=109)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_AllocateBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_AllocateBuffer_Response'>Controller_AllocateBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_AllocateBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_AssignThreadBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_AssignThreadBuffer_Result data-text="Controller_AssignThreadBuffer_Result"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=117)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_AssignThreadBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_AssignThreadBuffer_Response'>Controller_AssignThreadBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_AssignThreadBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_Initialize_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_Initialize_Result data-text="Controller_Initialize_Result"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=88)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_Initialize_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Initialize_Response'>Controller_Initialize_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_Initialize_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_ReleaseThreadBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_ReleaseThreadBuffer_Result data-text="Controller_ReleaseThreadBuffer_Result"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=123)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_ReleaseThreadBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_ReleaseThreadBuffer_Response'>Controller_ReleaseThreadBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_ReleaseThreadBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_Terminate_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_Terminate_Result data-text="Controller_Terminate_Result"}
*Defined in [fuchsia.hardware.cpu.insntrace/insntrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=97)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_Terminate_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Terminate_Response'>Controller_Terminate_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_Terminate_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="API_VERSION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=8">API_VERSION</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NUM_ADDR_RANGES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=15">MAX_NUM_ADDR_RANGES</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The maximum number of supported address ranges.</p>

</td>
        </tr>
    <tr id="MAX_NUM_TRACES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=12">MAX_NUM_TRACES</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The maximum number of traces that can be collected at once.
A &quot;trace&quot; is the instruction stream for one entity, cpu or thread.</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BufferDescriptor">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.cpu.insntrace/insntrace.fidl;l=80">BufferDescriptor</a></td>
            <td>
                <code>uint32</code></td>
            <td>
</td>
        </tr></table>

