[TOC]

# fuchsia.gpu.magma


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.gpu.magma/magma.fidl#20)*


### Connect {#fuchsia.gpu.magma/Device.Connect}

<p>Get the magma ipc channels.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>client_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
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

### DumpState {#fuchsia.gpu.magma/Device.DumpState}

<p>Dumps driver and hardware state.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dump_type</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### GetUnitTestStatus {#fuchsia.gpu.magma/Device.GetUnitTestStatus}

<p>For testing only - on non-test drivers this will close the channel.</p>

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

### Query {#fuchsia.gpu.magma/Device.Query}

<p>Get a parameter.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### QueryReturnsBuffer {#fuchsia.gpu.magma/Device.QueryReturnsBuffer}

<p>Get a parameter and store it in a new vmo.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>

### TestRestart {#fuchsia.gpu.magma/Device.TestRestart}

<p>For testing only.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## PerformanceCounterAccess {#PerformanceCounterAccess}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.gpu.magma/magma.fidl#134)*

<p>This protocol is implemented by ZX_PROTOCOL_GPU_PERFORMANCE_COUNTERS devices.</p>

### GetPerformanceCountToken {#fuchsia.gpu.magma/PerformanceCounterAccess.GetPerformanceCountToken}

<p>This access token is not used as an event, but is instead passed to
Primary.EnablePerformanceCounterAccess.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>access_token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

## Primary {#Primary}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.gpu.magma/magma.fidl#54)*


### AccessPerformanceCounters {#fuchsia.gpu.magma/Primary.AccessPerformanceCounters}

<p>Tries to enable performance counter FIDL messages. To be successful, |access_token| must
have been returned by PerformanceCounterAccess.GetPerformanceCountToken() from the matching
device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>access_token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



### CommitBuffer {#fuchsia.gpu.magma/Primary.CommitBuffer}

<p>Ensures that <code>page_count</code> pages starting at <code>page_offset</code> from the beginning of the
buffer are backed by physical memory.</p>

#### Request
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



### CreateContext {#fuchsia.gpu.magma/Primary.CreateContext}

<p>Creates context <code>context_id</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### DestroyContext {#fuchsia.gpu.magma/Primary.DestroyContext}

<p>Destroys context <code>context_id</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### EnableFlowControl {#fuchsia.gpu.magma/Primary.EnableFlowControl}

<p>Enables the events OnNotifyMessagesConsumed and OnNotifyMemoryImported.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### ExecuteCommandBufferWithResources {#fuchsia.gpu.magma/Primary.ExecuteCommandBufferWithResources}

<p>Submits a command buffer for execution on the GPU, with associated resources.</p>

#### Request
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



### ExecuteImmediateCommands {#fuchsia.gpu.magma/Primary.ExecuteImmediateCommands}

<p>Submits a series of commands for execution on the GPU without using a command buffer.</p>

#### Request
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



### GetError {#fuchsia.gpu.magma/Primary.GetError}

<p>Retrieve the current magma error status.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>magma_status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### ImportBuffer {#fuchsia.gpu.magma/Primary.ImportBuffer}

<p>Imports a buffer for use in the system driver.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>



### ImportObject {#fuchsia.gpu.magma/Primary.ImportObject}

<p>Imports an object for use in the system driver.</p>

#### Request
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
                <code>uint32</code>
            </td>
        </tr></table>



### IsPerformanceCounterAccessEnabled {#fuchsia.gpu.magma/Primary.IsPerformanceCounterAccessEnabled}

<p>Returns true if any AccessPerformanceCounters message has succeeded.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### MapBufferGpu {#fuchsia.gpu.magma/Primary.MapBufferGpu}

<p>Maps <code>page_count</code> pages of <code>buffer</code> from <code>page_offset</code> onto the GPU in the connection's
address space at <code>gpu_va</code>.  <code>flags</code> is a set of flags from <code>MAGMA_GPU_MAP_FLAGS</code> that
specify how the GPU can access the buffer.</p>

#### Request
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
                <code>uint64</code>
            </td>
        </tr></table>



### OnNotifyMemoryImported {#fuchsia.gpu.magma/Primary.OnNotifyMemoryImported}

<p>Indicates the given number of buffer memory bytes were imported by the server.
The caller should limit the amount of memory from inflight ImportBuffer messages:
(bytes sent - server imported) &lt;= Max (see QueryId::MAXIMUM_INFLIGHT_PARAMS).
This is a soft limit designed to prevent excessive memory consumption, but for large
messages the client may exceed the limit.
Memory is imported by the server as quickly as possible, however this event
is sent only when the consumed byte count reaches half the maximum; therefore,
if the client's count of inflight bytes is less than max/2, the client should send the
ImportBuffer message regardless of its size.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### OnNotifyMessagesConsumed {#fuchsia.gpu.magma/Primary.OnNotifyMessagesConsumed}

<p>Indicates the given number of messages were consumed by the server.
The caller should limit the number of inflight messages:
(messages sent - server consumed) &lt;= Max (see QueryId::MAXIMUM_INFLIGHT_PARAMS).
Messages are actually consumed by the server as quickly as possible, however this event
is sent by the server only when the consumed count reaches half the maximum.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### ReleaseBuffer {#fuchsia.gpu.magma/Primary.ReleaseBuffer}

<p>Destroys the buffer with <code>buffer_id</code> within this connection.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer_id</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr></table>



### ReleaseObject {#fuchsia.gpu.magma/Primary.ReleaseObject}

<p>Destroys the object with <code>object_id</code> within this connection.</p>

#### Request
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
                <code>uint32</code>
            </td>
        </tr></table>



### UnmapBufferGpu {#fuchsia.gpu.magma/Primary.UnmapBufferGpu}

<p>Releases the mapping at <code>gpu_va</code> from the GPU.
Buffers will also be implicitly unmapped when released.</p>

#### Request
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

### CommandBuffer {#CommandBuffer}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.gpu.magma/magma.fidl#49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>batch_buffer_resource_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>batch_start_offset</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Resource {#Resource}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.gpu.magma/magma.fidl#43)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### QueryId {#QueryId}
Type: <code>uint32</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.gpu.magma/magma.fidl#9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>VENDOR_ID</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>DEVICE_ID</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>IS_TEST_RESTART_SUPPORTED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>IS_TOTAL_TIME_SUPPORTED</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr>
            <td><code>MINIMUM_MAPPABLE_ADDRESS</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr>
            <td><code>MAXIMUM_INFLIGHT_PARAMS</code></td>
            <td><code>5</code></td>
            <td><p>Upper 32bits: max inflight messages, lower 32bits: max inflight memory (MB)</p>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="kReceiveBufferSize">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.gpu.magma/magma.fidl#41">kReceiveBufferSize</a></td>
            <td>
                    <code>2048</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Primary declarations.</p>
</td>
        </tr>
    
</table>



