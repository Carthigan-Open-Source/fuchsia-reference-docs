<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.gpu.magma



## **PROTOCOLS**

## DependencyInjection {#DependencyInjection}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=378)*

<p>This protocol is implemented by ZX_PROTOCOL_GPU_DEPENDENCY_INJECTION devices. It's used
to inject dependencies on other services into the MSD. It can be used
only by a privileged process.</p>


### SetMemoryPressureProvider {#DependencyInjection.SetMemoryPressureProvider}

<p>Provides a <code>fuchsia.memorypressure.Provider</code> implementation to the MSD.</p>


#### Request {#DependencyInjection.SetMemoryPressureProvider_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>provider</code></td>
            <td>
                <code><a class='link' href='../fuchsia.memorypressure/'>fuchsia.memorypressure</a>/<a class='link' href='../fuchsia.memorypressure/#Provider'>Provider</a></code>
            </td>
        </tr></table>



## Device {#Device}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=65)*



### Connect {#Device.Connect}

<p>Get the magma ipc channels.</p>


#### Request {#Device.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>client_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Device.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>primary_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr><tr>
            <td><code>notification_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>

### DumpState {#Device.DumpState}

<p>Dumps driver and hardware state.</p>


#### Request {#Device.DumpState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dump_type</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### GetIcdList {#Device.GetIcdList}

<p>Gets a list of ICDs that can be used with this magma device. The list is sorted in descending
order of preference.</p>


#### Request {#Device.GetIcdList_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetIcdList_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>icd_list</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#IcdInfo'>IcdInfo</a>&gt;[8]</code>
            </td>
        </tr></table>

### GetUnitTestStatus {#Device.GetUnitTestStatus}

<p>For testing only - on non-test drivers this will close the channel.</p>


#### Request {#Device.GetUnitTestStatus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetUnitTestStatus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Query2 {#Device.Query2}

<p>Returns a parameter, or an error.</p>


#### Request {#Device.Query2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Device.Query2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_Query2_Result'>Device_Query2_Result</a></code>
            </td>
        </tr></table>

### QueryReturnsBuffer {#Device.QueryReturnsBuffer}

<p>Returns a buffer, or an error.</p>


#### Request {#Device.QueryReturnsBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Device.QueryReturnsBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_QueryReturnsBuffer_Result'>Device_QueryReturnsBuffer_Result</a></code>
            </td>
        </tr></table>

### TestRestart {#Device.TestRestart}

<p>For testing only.</p>


#### Request {#Device.TestRestart_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## PerformanceCounterAccess {#PerformanceCounterAccess}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=355)*

<p>This protocol is implemented by ZX_PROTOCOL_GPU_PERFORMANCE_COUNTERS devices.</p>


### GetPerformanceCountToken {#PerformanceCounterAccess.GetPerformanceCountToken}

<p>This access token is not used as an event, but is instead passed to
Primary.EnablePerformanceCounterAccess.</p>


#### Request {#PerformanceCounterAccess.GetPerformanceCountToken_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PerformanceCounterAccess.GetPerformanceCountToken_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>access_token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

## PerformanceCounterEvents {#PerformanceCounterEvents}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=363)*



### OnPerformanceCounterReadCompleted {#PerformanceCounterEvents.OnPerformanceCounterReadCompleted}

<p>Signals that a performance counter buffer has data. These will be output in the order of
when the reads are completed.</p>




#### Response {#PerformanceCounterEvents.OnPerformanceCounterReadCompleted_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>trigger_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>buffer_id</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr><tr>
            <td><code>buffer_offset</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#ResultFlags'>ResultFlags</a></code>
            </td>
        </tr></table>

## Primary {#Primary}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=168)*

<p>If a system driver error occurs, the connection will be closed and a Status sent via epitaph.
If negative, the Epitaph represents a Zircon error.</p>


### AccessPerformanceCounters {#Primary.AccessPerformanceCounters}

<p>Tries to enable performance counter FIDL messages. To be successful, |access_token| must
have been returned by PerformanceCounterAccess.GetPerformanceCountToken() from the matching
device.</p>


#### Request {#Primary.AccessPerformanceCounters_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>access_token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



### AddPerformanceCounterBufferOffsetsToPool {#Primary.AddPerformanceCounterBufferOffsetsToPool}

<p>Adds set of a offsets into buffers to the pool. |offsets[n].buffer_id| is the koid of a
buffer that was previously imported using ImportBuffer(). The same buffer may be added to
multiple pools. The pool will hold on to a reference to the buffer even after ReleaseBuffer
is called.  When dumped into this entry, counters will be written starting at
|buffer_offset| bytes into the buffer, and up to |offsets[n].buffer_offset| +
|offsets[n].buffer_size|. |offsets[n].buffer_size| must be large enough to fit all enabled
counters. Performance counter access must have been enabled using AccessPerformanceCounters
before calling this method.</p>


#### Request {#Primary.AddPerformanceCounterBufferOffsetsToPool_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pool</code></td>
            <td>
                <code><a class='link' href='#PerfCountPoolId'>PerfCountPoolId</a></code>
            </td>
        </tr><tr>
            <td><code>offsets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BufferOffset'>BufferOffset</a>&gt;[64]</code>
            </td>
        </tr></table>



### BufferRangeOp {#Primary.BufferRangeOp}

<p>Perform an operation on a range of the buffer, starting at <code>start_bytes</code> and <code>length</code> bytes
long.</p>


#### Request {#Primary.BufferRangeOp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer_id</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr><tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#BufferOp'>BufferOp</a></code>
            </td>
        </tr><tr>
            <td><code>start_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### ClearPerformanceCounters {#Primary.ClearPerformanceCounters}

<p>Sets the values of all listed performance counters to 0. May not be supported by some
hardware. Performance counter access must have been enabled using AccessPerformanceCounters
before calling this method.</p>


#### Request {#Primary.ClearPerformanceCounters_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>counters</code></td>
            <td>
                <code>vector&lt;uint64&gt;[64]</code>
            </td>
        </tr></table>



### CommitBuffer {#Primary.CommitBuffer}

<p>DEPRECATED and replaced by BufferOp.POPULATE_TABLES. Ensures that <code>page_count</code> pages
starting at <code>page_offset</code> from the beginning of the buffer are backed by physical memory.</p>
<p><b>DEPRECATED </b></p>

#### Request {#Primary.CommitBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer_id</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr><tr>
            <td><code>page_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>page_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### CreateContext {#Primary.CreateContext}

<p>Creates context <code>context_id</code>.</p>


#### Request {#Primary.CreateContext_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### CreatePerformanceCounterBufferPool {#Primary.CreatePerformanceCounterBufferPool}

<p>Creates a pool of buffers that performance counters can be dumped into. |pool| can be an
arbitrary integer that's currently not in use. Performance counter access must have been
enabled using AccessPerformanceCounters before calling this method.</p>


#### Request {#Primary.CreatePerformanceCounterBufferPool_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pool</code></td>
            <td>
                <code><a class='link' href='#PerfCountPoolId'>PerfCountPoolId</a></code>
            </td>
        </tr><tr>
            <td><code>event_channel</code></td>
            <td>
                <code>request&lt;<a class='link' href='#PerformanceCounterEvents'>PerformanceCounterEvents</a>&gt;</code>
            </td>
        </tr></table>



### DestroyContext {#Primary.DestroyContext}

<p>Destroys context <code>context_id</code>.</p>


#### Request {#Primary.DestroyContext_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### DumpPerformanceCounters {#Primary.DumpPerformanceCounters}

<p>Triggers dumping of the performance counters into a buffer pool. May fail silently if there
are no buffers in the pool. |trigger_id| is an arbitrary ID assigned by the client that can
be returned in OnPerformanceCounterReadCompleted. Performance counter access must have been
enabled using AccessPerformanceCounters before calling this method.</p>


#### Request {#Primary.DumpPerformanceCounters_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pool</code></td>
            <td>
                <code><a class='link' href='#PerfCountPoolId'>PerfCountPoolId</a></code>
            </td>
        </tr><tr>
            <td><code>trigger_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### EnableFlowControl {#Primary.EnableFlowControl}

<p>Enables the events OnNotifyMessagesConsumed and OnNotifyMemoryImported.</p>


#### Request {#Primary.EnableFlowControl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### EnablePerformanceCounters {#Primary.EnablePerformanceCounters}

<p>Enables a set of performance counters (the precise definition depends on the GPU driver).
Disables enabled performance counters that are not in the new set. Performance counters will
also be automatically disabled on connection close. Performance counter access must have
been enabled using AccessPerformanceCounters before calling this method.</p>


#### Request {#Primary.EnablePerformanceCounters_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>counters</code></td>
            <td>
                <code>vector&lt;uint64&gt;[64]</code>
            </td>
        </tr></table>



### ExecuteCommandBufferWithResources {#Primary.ExecuteCommandBufferWithResources}

<p>Deprecated:
Submits a command buffer for execution on the GPU, with associated resources.</p>


#### Request {#Primary.ExecuteCommandBufferWithResources_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>command_buffer</code></td>
            <td>
                <code><a class='link' href='#CommandBuffer'>CommandBuffer</a></code>
            </td>
        </tr><tr>
            <td><code>resources</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Resource'>Resource</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>wait_semaphores</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
        </tr><tr>
            <td><code>signal_semaphores</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
        </tr></table>



### ExecuteCommandBufferWithResources2 {#Primary.ExecuteCommandBufferWithResources2}

<p>Submits a command buffer for execution on the GPU, with associated resources.</p>


#### Request {#Primary.ExecuteCommandBufferWithResources2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>command_buffer</code></td>
            <td>
                <code><a class='link' href='#CommandBuffer2'>CommandBuffer2</a></code>
            </td>
        </tr><tr>
            <td><code>resources</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Resource'>Resource</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>wait_semaphores</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
        </tr><tr>
            <td><code>signal_semaphores</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
        </tr></table>



### ExecuteImmediateCommands {#Primary.ExecuteImmediateCommands}

<p>Submits a series of commands for execution on the GPU without using a command buffer.</p>


#### Request {#Primary.ExecuteImmediateCommands_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>command_data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[2048]</code>
            </td>
        </tr><tr>
            <td><code>semaphores</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
        </tr></table>



### ImportObject {#Primary.ImportObject}

<p>Imports an object for use in the system driver.</p>


#### Request {#Primary.ImportObject_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>object</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr><tr>
            <td><code>object_type</code></td>
            <td>
                <code><a class='link' href='#ObjectType'>ObjectType</a></code>
            </td>
        </tr></table>



### IsPerformanceCounterAccessEnabled {#Primary.IsPerformanceCounterAccessEnabled}

<p>Returns true if any AccessPerformanceCounters message has succeeded.</p>


#### Request {#Primary.IsPerformanceCounterAccessEnabled_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Primary.IsPerformanceCounterAccessEnabled_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### MapBufferGpu {#Primary.MapBufferGpu}

<p>Maps <code>page_count</code> pages of <code>buffer</code> from <code>page_offset</code> onto the GPU in the connection's
address space at <code>gpu_va</code>.  <code>flags</code> is a set of flags from <code>MAGMA_GPU_MAP_FLAGS</code> that
specify how the GPU can access the buffer.</p>


#### Request {#Primary.MapBufferGpu_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer_id</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr><tr>
            <td><code>gpu_va</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>page_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>page_count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#MapFlags'>MapFlags</a></code>
            </td>
        </tr></table>



### OnNotifyMemoryImported {#Primary.OnNotifyMemoryImported}

<p>Indicates the given number of buffer memory bytes were imported by the server.
The caller should limit the amount of memory from inflight ImportBuffer messages:
(bytes sent - server imported) &lt;= Max (see QueryId::MAXIMUM_INFLIGHT_PARAMS).
This is a soft limit designed to prevent excessive memory consumption, but for large
messages the client may exceed the limit.
Memory is imported by the server as quickly as possible, however this event
is sent only when the consumed byte count reaches half the maximum; therefore,
if the client's count of inflight bytes is less than max/2, the client should send the
ImportBuffer message regardless of its size.</p>




#### Response {#Primary.OnNotifyMemoryImported_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### OnNotifyMessagesConsumed {#Primary.OnNotifyMessagesConsumed}

<p>Indicates the given number of messages were consumed by the server.
The caller should limit the number of inflight messages:
(messages sent - server consumed) &lt;= Max (see QueryId::MAXIMUM_INFLIGHT_PARAMS).
Messages are actually consumed by the server as quickly as possible, however this event
is sent by the server only when the consumed count reaches half the maximum.</p>




#### Response {#Primary.OnNotifyMessagesConsumed_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### ReleaseObject {#Primary.ReleaseObject}

<p>Destroys the object with <code>object_id</code> within this connection.</p>


#### Request {#Primary.ReleaseObject_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>object_id</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr><tr>
            <td><code>object_type</code></td>
            <td>
                <code><a class='link' href='#ObjectType'>ObjectType</a></code>
            </td>
        </tr></table>



### ReleasePerformanceCounterBufferPool {#Primary.ReleasePerformanceCounterBufferPool}

<p>Releases a pool of performance counter buffers. Performance counter access must have been
enabled using AccessPerformanceCounters before calling this method.</p>


#### Request {#Primary.ReleasePerformanceCounterBufferPool_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pool</code></td>
            <td>
                <code><a class='link' href='#PerfCountPoolId'>PerfCountPoolId</a></code>
            </td>
        </tr></table>



### RemovePerformanceCounterBufferFromPool {#Primary.RemovePerformanceCounterBufferFromPool}

<p>Removes every offset of a buffer from the pool. Once this is method is finished being
handled on the server, no more dumps will be processed into this buffer. In-flight dumps
into this buffer may be lost.  Performance counter access must have been enabled using
AccessPerformanceCounters before calling this method.</p>


#### Request {#Primary.RemovePerformanceCounterBufferFromPool_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pool</code></td>
            <td>
                <code><a class='link' href='#PerfCountPoolId'>PerfCountPoolId</a></code>
            </td>
        </tr><tr>
            <td><code>buffer_id</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr></table>



### Sync {#Primary.Sync}

<p>Incurs a round-trip to the system driver, used to ensure all previous messages are seen.</p>


#### Request {#Primary.Sync_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Primary.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### UnmapBufferGpu {#Primary.UnmapBufferGpu}

<p>Releases the mapping at <code>gpu_va</code> from the GPU.
Buffers will also be implicitly unmapped when released.</p>


#### Request {#Primary.UnmapBufferGpu_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer_id</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr><tr>
            <td><code>gpu_va</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>





## **STRUCTS**

### BufferOffset  {#BufferOffset data-text="BufferOffset"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=160)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BufferOffset.buffer_id">
            <td><code>buffer_id</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BufferOffset.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BufferOffset.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CommandBuffer  {#CommandBuffer data-text="CommandBuffer"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=127)*

<p>Deprecated</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CommandBuffer.batch_buffer_resource_index">
            <td><code>batch_buffer_resource_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Index of the resource containing instructions to start the command buffer.</p>

</td>
            <td>No default</td>
        </tr><tr id="CommandBuffer.batch_start_offset">
            <td><code>batch_start_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Starting offset within the resource.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### CommandBuffer2  {#CommandBuffer2 data-text="CommandBuffer2"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=139)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CommandBuffer2.batch_buffer_resource_index">
            <td><code>batch_buffer_resource_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Index of the resource containing instructions to start the command buffer.</p>

</td>
            <td>No default</td>
        </tr><tr id="CommandBuffer2.batch_start_offset">
            <td><code>batch_start_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Starting offset within the resource.</p>

</td>
            <td>No default</td>
        </tr><tr id="CommandBuffer2.flags">
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#CommandBufferFlags'>CommandBufferFlags</a></code>
            </td>
            <td><p>Flags.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Device_Query2_Response  {#Device_Query2_Response data-text="Device_Query2_Response"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=69)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_Query2_Response.result">
            <td><code>result</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_QueryReturnsBuffer_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_QueryReturnsBuffer_Response data-text="Device_QueryReturnsBuffer_Response"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=76)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_QueryReturnsBuffer_Response.buffer">
            <td><code>buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Resource  {#Resource data-text="Resource"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=120)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Resource.buffer">
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Resource.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Resource.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BufferOp [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BufferOp}
Type: <code>uint32</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=40)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BufferOp.POPULATE_TABLES">
            <td><code>POPULATE_TABLES</code></td>
            <td><code>1</code></td>
            <td><p>Eagerly populate GPU page tables with the pages mapping in this range, committing pages as
needed. This is not needed for MAGMA_GPU_MAP_FLAG_GROWABLE allocations, since the page
tables will be populated on demand.</p>

</td>
        </tr><tr id="BufferOp.DEPOPULATE_TABLES">
            <td><code>DEPOPULATE_TABLES</code></td>
            <td><code>2</code></td>
            <td><p>Depopulate GPU page table mappings for this range. This prevents the GPU from accessing
pages in that range, but the pages retain their contents.</p>

</td>
        </tr></table>

### ObjectType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ObjectType}
Type: <code>uint32</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=35)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ObjectType.SEMAPHORE">
            <td><code>SEMAPHORE</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="ObjectType.BUFFER">
            <td><code>BUFFER</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr></table>

### QueryId [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#QueryId}
Type: <code>uint32</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=10)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="QueryId.VENDOR_ID">
            <td><code>VENDOR_ID</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="QueryId.DEVICE_ID">
            <td><code>DEVICE_ID</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="QueryId.IS_TEST_RESTART_SUPPORTED">
            <td><code>IS_TEST_RESTART_SUPPORTED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="QueryId.IS_TOTAL_TIME_SUPPORTED">
            <td><code>IS_TOTAL_TIME_SUPPORTED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="QueryId.MAXIMUM_INFLIGHT_PARAMS">
            <td><code>MAXIMUM_INFLIGHT_PARAMS</code></td>
            <td><code>5</code></td>
            <td><p>Upper 32bits: max inflight messages, lower 32bits: max inflight memory (MB)</p>

</td>
        </tr><tr id="QueryId.VENDOR_QUERY_0">
            <td><code>VENDOR_QUERY_0</code></td>
            <td><code>10000</code></td>
            <td><p>Vendor specific query IDs start here</p>

</td>
        </tr></table>

### Status [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Status}
Type: <code>uint32</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=22)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Status.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Status.INVALID_ARGS">
            <td><code>INVALID_ARGS</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Status.ACCESS_DENIED">
            <td><code>ACCESS_DENIED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="Status.MEMORY_ERROR">
            <td><code>MEMORY_ERROR</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="Status.CONTEXT_KILLED">
            <td><code>CONTEXT_KILLED</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="Status.CONNECTION_LOST">
            <td><code>CONNECTION_LOST</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="Status.TIMED_OUT">
            <td><code>TIMED_OUT</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="Status.UNIMPLEMENTED">
            <td><code>UNIMPLEMENTED</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="Status.BAD_STATE">
            <td><code>BAD_STATE</code></td>
            <td><code>9</code></td>
            <td><p>An object was not in the right state for an operation on it.</p>

</td>
        </tr></table>



## **TABLES**

### IcdInfo  {#IcdInfo data-text="IcdInfo"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=57)*

<p>Information about an ICD implementation that can be used with a magma device.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="IcdInfo.component_url">
            <td>1</td>
            <td><code>component_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>URL of the component implementation that provides the ICD.</p>

</td>
        </tr><tr id="IcdInfo.flags">
            <td>2</td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#IcdFlags'>IcdFlags</a></code>
            </td>
            <td><p>Flags describing the basic capabilities of the ICD, including what APIs it supports.</p>

</td>
        </tr></table>



## **UNIONS**

### Device_Query2_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_Query2_Result data-text="Device_Query2_Result"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=69)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_Query2_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Query2_Response'>Device_Query2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_Query2_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_QueryReturnsBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_QueryReturnsBuffer_Result data-text="Device_QueryReturnsBuffer_Result"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=76)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_QueryReturnsBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_QueryReturnsBuffer_Response'>Device_QueryReturnsBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_QueryReturnsBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### CommandBufferFlags [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CommandBufferFlags}
Type: <code>uint64</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=134)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CommandBufferFlags.VENDOR_FLAG_0">
            <td>VENDOR_FLAG_0</td>
            <td>65536</td>
            <td><p>Vendor specific definitions start here</p>

</td>
        </tr></table>

### IcdFlags [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#IcdFlags}
Type: <code>uint32</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=52)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="IcdFlags.SUPPORTS_VULKAN">
            <td>SUPPORTS_VULKAN</td>
            <td>1</td>
            <td>
</td>
        </tr></table>

### MapFlags [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#MapFlags}
Type: <code>uint64</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=111)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MapFlags.READ">
            <td>READ</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="MapFlags.WRITE">
            <td>WRITE</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="MapFlags.EXECUTE">
            <td>EXECUTE</td>
            <td>4</td>
            <td>
</td>
        </tr><tr id="MapFlags.GROWABLE">
            <td>GROWABLE</td>
            <td>8</td>
            <td>
</td>
        </tr><tr id="MapFlags.VENDOR_FLAG_0">
            <td>VENDOR_FLAG_0</td>
            <td>65536</td>
            <td><p>Vendor specific definitions start here</p>

</td>
        </tr></table>

### ResultFlags [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ResultFlags}
Type: <code>uint32</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=154)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ResultFlags.DISCONTINUITY">
            <td>DISCONTINUITY</td>
            <td>1</td>
            <td><p>This bit is set in result_flags if the performance counters missed some samples, e.g. due to
the GPU being in protected mode for part of the time.</p>

</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ICD_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=50">MAX_ICD_COUNT</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_IMMEDIATE_COMMANDS_DATA_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=109">MAX_IMMEDIATE_COMMANDS_DATA_SIZE</a></td>
            <td>
                    <code>2048</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The batch size used to send multiple immediate commands in a single message.</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PerfCountPoolId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=152">PerfCountPoolId</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>Performance counter pools contain byte ranges of buffers. Whenever a performance counter dump is
triggered, the driver removes a range from the pool, writes the performance counter values from
the hardware into it, then signals the client using OnPerformanceCounterReadCompleted. Pool IDs
are arbitrary uint64 values that are allocated by the client.</p>

</td>
        </tr></table>

