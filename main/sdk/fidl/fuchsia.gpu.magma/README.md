<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.gpu.magma

<p>Magma is the driver model for GPUs/NPUs on Fuchsia.</p>
<p>Magma has two driver components: a hardware-specific library loaded into each application’s
address space ("client driver", sometimes known as "Installable client driver" or "ICD");
and the Magma system driver that interfaces with the hardware.
The communication protocols between the two driver pieces are defined here.</p>
<p>Some names have a numeric suffix (eg, BufferRangeOp2); the number is a detail of how the
protocols have evolved, and can be ignored.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>


## **PROTOCOLS**

## CombinedDevice {#CombinedDevice}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=124)*
<p>A combination of all the production |Device| protocols. This protocol is implemented on the
Magma service side and should not be used by clients.</p>


### Connect2 {#CombinedDevice.Connect2}

<p>Creates a connection to the device comprised of two IPC channels.
The primary channel is for the Primary protocol (see below).  The notification channel is
used for vendor-specific messages which are sent only in the reverse (server-client)
direction, typically in response to client command completion.</p>



#### Request {#CombinedDevice.Connect2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>client_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>primary_channel</code></td>
            <td>
                <code>server_end:<a class='link' href='#Primary'>Primary</a></code>
            </td>
        </tr>
        <tr>
            <td><code>notification_channel</code></td>
            <td>
                <code>server_end:<a class='link' href='#Notification'>Notification</a></code>
            </td>
        </tr>
</table>


### DumpState {#CombinedDevice.DumpState}

<p>Dumps driver and hardware state to the log.</p>



#### Request {#CombinedDevice.DumpState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dump_type</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


### GetIcdList {#CombinedDevice.GetIcdList}

<p>Returns a list of ICDs that can be used with this Magma device. The list is sorted in
descending order of preference.</p>



#### Request {#CombinedDevice.GetIcdList_Request}

&lt;EMPTY&gt;


#### Response {#CombinedDevice.GetIcdList_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>icd_list</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#IcdInfo'>IcdInfo</a>&gt;:8</code>
            </td>
        </tr>
</table>

### Query {#CombinedDevice.Query}

<p>On success, returns a result either in a buffer or a simple value.</p>



#### Request {#CombinedDevice.Query_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>query_id</code></td>
            <td>
                <code><a class='link' href='#QueryId'>QueryId</a></code>
            </td>
        </tr>
</table>


#### Response {#CombinedDevice.Query_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Query_Result'>Device_Query_Result</a></code>
            </td>
        </tr>
</table>

## DebugUtils {#DebugUtils}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=630)*
<p>Low-level protocol exposed by the GPU driver used mainly for testing and debugging the driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### SetPowerState {#DebugUtils.SetPowerState}

<p>Set the GPU power state. Returns after the transition is complete.</p>



#### Request {#DebugUtils.SetPowerState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>power_state</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
</table>


#### Response {#DebugUtils.SetPowerState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DebugUtils_SetPowerState_Result'>DebugUtils_SetPowerState_Result</a></code>
            </td>
        </tr>
</table>

## DependencyInjection {#DependencyInjection}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=542)*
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
                <code>client_end:<a class='link' href='../fuchsia.memorypressure/'>fuchsia.memorypressure</a>/<a class='link' href='../fuchsia.memorypressure/#Provider'>Provider</a></code>
            </td>
        </tr>
</table>


## Device {#Device}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=85)*
<p>The Magma Device protocol allow clients to learn about the hardware by making queries, such as
device and vendor IDs, and which client drivers are supported by the device's system driver.<br />
To engage further with the device, clients may establish connections formed of channel pairs:
a primary channel for making requests (see Primary protocol below), and a secondary channel
for receiving notification messages (see Notification protocol below).</p>


### Connect2 {#Device.Connect2}

<p>Creates a connection to the device comprised of two IPC channels.
The primary channel is for the Primary protocol (see below).  The notification channel is
used for vendor-specific messages which are sent only in the reverse (server-client)
direction, typically in response to client command completion.</p>



#### Request {#Device.Connect2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>client_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>primary_channel</code></td>
            <td>
                <code>server_end:<a class='link' href='#Primary'>Primary</a></code>
            </td>
        </tr>
        <tr>
            <td><code>notification_channel</code></td>
            <td>
                <code>server_end:<a class='link' href='#Notification'>Notification</a></code>
            </td>
        </tr>
</table>


### Query {#Device.Query}

<p>On success, returns a result either in a buffer or a simple value.</p>



#### Request {#Device.Query_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>query_id</code></td>
            <td>
                <code><a class='link' href='#QueryId'>QueryId</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.Query_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Query_Result'>Device_Query_Result</a></code>
            </td>
        </tr>
</table>

## DiagnosticDevice {#DiagnosticDevice}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=106)*
<p>Methods used to expose diagnostics from the Magma device.</p>


### DumpState {#DiagnosticDevice.DumpState}

<p>Dumps driver and hardware state to the log.</p>



#### Request {#DiagnosticDevice.DumpState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dump_type</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


## IcdLoaderDevice {#IcdLoaderDevice}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=114)*
<p>Methods implemented by an MSD and exposed for use of an ICD loader.</p>


### GetIcdList {#IcdLoaderDevice.GetIcdList}

<p>Returns a list of ICDs that can be used with this Magma device. The list is sorted in
descending order of preference.</p>



#### Request {#IcdLoaderDevice.GetIcdList_Request}

&lt;EMPTY&gt;


#### Response {#IcdLoaderDevice.GetIcdList_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>icd_list</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#IcdInfo'>IcdInfo</a>&gt;:8</code>
            </td>
        </tr>
</table>

## Notification {#Notification}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=502)*
<p>This protocol is empty as the message contents are vendor specific.</p>


## PerformanceCounterAccess {#PerformanceCounterAccess}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=505)*
<p>This protocol is implemented by ZX_PROTOCOL_GPU_PERFORMANCE_COUNTERS devices.</p>


### GetPerformanceCountToken {#PerformanceCounterAccess.GetPerformanceCountToken}

<p>This access token is not used as an event, but is instead passed to
Primary.EnablePerformanceCounterAccess.</p>



#### Request {#PerformanceCounterAccess.GetPerformanceCountToken_Request}

&lt;EMPTY&gt;


#### Response {#PerformanceCounterAccess.GetPerformanceCountToken_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>access_token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr>
</table>

## PerformanceCounterEvents {#PerformanceCounterEvents}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=518)*


### OnPerformanceCounterReadCompleted {#PerformanceCounterEvents.OnPerformanceCounterReadCompleted}

<p>Signals that a performance counter buffer has data. These will be output in the order of
when the reads are completed.</p>




#### Response {#PerformanceCounterEvents.OnPerformanceCounterReadCompleted_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest'>PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest</a></code>
            </td>
        </tr>
</table>

## PowerElementProvider {#PowerElementProvider}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=582)*
<p>This protocol is used to retrieve information on the power levels that this driver provides.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetClockSpeedLevel {#PowerElementProvider.GetClockSpeedLevel}

<p>Get a power level that represents the GPU clock being set to at least a target frequency.
The power level may allow the GPU to idle or turn off, as long as the clock frequency
remains the same.</p>



#### Request {#PowerElementProvider.GetClockSpeedLevel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PowerElementProviderGetClockSpeedLevelRequest'>PowerElementProviderGetClockSpeedLevelRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PowerElementProvider.GetClockSpeedLevel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PowerElementProvider_GetClockSpeedLevel_Result'>PowerElementProvider_GetClockSpeedLevel_Result</a></code>
            </td>
        </tr>
</table>

### GetPowerGoals {#PowerElementProvider.GetPowerGoals}

<p>Retrieve a list of power goals that the hardware can attempt to achieve.</p>



#### Request {#PowerElementProvider.GetPowerGoals_Request}

&lt;EMPTY&gt;


#### Response {#PowerElementProvider.GetPowerGoals_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PowerElementProvider_GetPowerGoals_Result'>PowerElementProvider_GetPowerGoals_Result</a></code>
            </td>
        </tr>
</table>

### SetClockLimit {#PowerElementProvider.SetClockLimit}

<p>Limit the clock to at most a specific frequency.</p>



#### Request {#PowerElementProvider.SetClockLimit_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PowerElementProviderSetClockLimitRequest'>PowerElementProviderSetClockLimitRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PowerElementProvider.SetClockLimit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PowerElementProvider_SetClockLimit_Result'>PowerElementProvider_SetClockLimit_Result</a></code>
            </td>
        </tr>
</table>

## Primary {#Primary}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=257)*
<p>If a system driver error occurs, or if the client sends a message that the client should have
known is invalid, the connection will be closed and a zx.Status sent via epitaph.</p>


### AddPerformanceCounterBufferOffsetsToPool {#Primary.AddPerformanceCounterBufferOffsetsToPool}

<p>Adds a set of offsets into buffers to the pool. |offsets[n].buffer_id| is the id of a
buffer that was previously imported using ImportBuffer(). The same buffer may be added to
multiple pools. The pool will hold on to a reference to the buffer even after ReleaseBuffer
is called.  When dumped into this entry, counters will be written starting at
|offsets[n].buffer_offset| bytes into the buffer, and up to |offsets[n].buffer_offset| +
|offsets[n].buffer_size|. |offsets[n].buffer_size| must be large enough to fit all enabled
counters. Performance counter access must have been enabled using
EnablePerformanceCounterAccess before calling this method.</p>



#### Request {#Primary.AddPerformanceCounterBufferOffsetsToPool_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pool_id</code></td>
            <td>
                <code><a class='link' href='#PerformanceCounterPoolId'>PerformanceCounterPoolId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>offsets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BufferRange'>BufferRange</a>&gt;:64</code>
            </td>
        </tr>
</table>


### BufferRangeOp2 {#Primary.BufferRangeOp2}

<p>Perform an operation on a range of the buffer.</p>



#### Request {#Primary.BufferRangeOp2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>op</code></td>
            <td>
                <code><a class='link' href='#BufferOp'>BufferOp</a></code>
            </td>
        </tr>
        <tr>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#BufferRange'>BufferRange</a></code>
            </td>
        </tr>
</table>


### ClearPerformanceCounters {#Primary.ClearPerformanceCounters}

<p>Sets the values of all listed performance counters to 0. May not be supported by some
hardware. Performance counter access must have been enabled using
EnablePerformanceCounterAccess before calling this method.</p>



#### Request {#Primary.ClearPerformanceCounters_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>counters</code></td>
            <td>
                <code><a class='link' href='#PerformanceCounterSet'>PerformanceCounterSet</a></code>
            </td>
        </tr>
</table>


### CreateBuffer {#Primary.CreateBuffer}

<p>Creates a buffer whose memory is allocated by the system driver, and imports it into this
connection with the client-chosen <code>object_id</code>, as if by ImportObject. Returns a handle to
the buffer's memory.</p>
<p>Unlike ImportObject, failures the client may recover from are returned as an error:
&#42; ZX_ERR_ALREADY_EXISTS if <code>object_id</code> is already in use in this connection, or conflicts
with state in the system driver. The client may retry with another id.
&#42; ZX_ERR_NOT_SUPPORTED if the system driver doesn't support remote allocation, or doesn't
support the given flags.</p>
<ul>
<li>ZX_ERR_NO_MEMORY if the allocation fails.</li>
<li>Other errors reported by the system driver, except invalid arguments.</li>
</ul>
<p>A request without <code>size</code> or <code>object_id</code>, or that the system driver rejects as invalid,
closes the connection with ZX_ERR_INVALID_ARGS.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>



#### Request {#Primary.CreateBuffer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PrimaryCreateBufferRequest'>PrimaryCreateBufferRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Primary.CreateBuffer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Primary_CreateBuffer_Result'>Primary_CreateBuffer_Result</a></code>
            </td>
        </tr>
</table>

### CreateContext {#Primary.CreateContext}

<p>Creates context <code>context_id</code> for use in command execution.  A context may be associated
with hardware state.
DEPRECATED: Please use CreateContext2.
TODO(https://fxbug.dev/413030654): Fully deprecate this API.</p>



#### Request {#Primary.CreateContext_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>context_id</code></td>
            <td>
                <code><a class='link' href='#ContextId'>ContextId</a></code>
            </td>
        </tr>
</table>


### CreateContext2 {#Primary.CreateContext2}

<p>Creates context <code>context_id</code> for use in command execution.  A context may be associated
with hardware state.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>



#### Request {#Primary.CreateContext2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>context_id</code></td>
            <td>
                <code><a class='link' href='#ContextId'>ContextId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>priority</code></td>
            <td>
                <code><a class='link' href='#Priority'>Priority</a></code>
            </td>
        </tr>
</table>


### CreatePerformanceCounterBufferPool {#Primary.CreatePerformanceCounterBufferPool}

<p>Creates a pool of buffers that performance counters can be dumped into. Performance counter
access must have been enabled using EnablePerformanceCounterAccess before calling this
method.</p>



#### Request {#Primary.CreatePerformanceCounterBufferPool_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pool_id</code></td>
            <td>
                <code><a class='link' href='#PerformanceCounterPoolId'>PerformanceCounterPoolId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>event_channel</code></td>
            <td>
                <code>server_end:<a class='link' href='#PerformanceCounterEvents'>PerformanceCounterEvents</a></code>
            </td>
        </tr>
</table>


### DestroyContext {#Primary.DestroyContext}

<p>Destroys context <code>context_id</code>.</p>



#### Request {#Primary.DestroyContext_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>context_id</code></td>
            <td>
                <code><a class='link' href='#ContextId'>ContextId</a></code>
            </td>
        </tr>
</table>


### DumpPerformanceCounters {#Primary.DumpPerformanceCounters}

<p>Triggers dumping of the performance counters into a buffer pool. May fail silently if there
are no buffers in the pool. |trigger_id| is an arbitrary ID assigned by the client that can
be returned in OnPerformanceCounterReadCompleted. Performance counter access must have been
enabled using EnablePerformanceCounterAccess before calling this method.</p>



#### Request {#Primary.DumpPerformanceCounters_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pool_id</code></td>
            <td>
                <code><a class='link' href='#PerformanceCounterPoolId'>PerformanceCounterPoolId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>trigger_id</code></td>
            <td>
                <code><a class='link' href='#PerformanceCounterTriggerId'>PerformanceCounterTriggerId</a></code>
            </td>
        </tr>
</table>


### EnableFlowControl {#Primary.EnableFlowControl}

<p>Enables the events OnNotifyMessagesConsumed and OnNotifyMemoryImported.</p>



#### Request {#Primary.EnableFlowControl_Request}

&lt;EMPTY&gt;


### EnablePerformanceCounterAccess {#Primary.EnablePerformanceCounterAccess}

<p>Tries to enable performance counter FIDL messages. To be successful, |access_token| must
have been returned by PerformanceCounterAccess.GetPerformanceCountToken() from the matching
device.</p>



#### Request {#Primary.EnablePerformanceCounterAccess_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>access_token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr>
</table>


### EnablePerformanceCounters {#Primary.EnablePerformanceCounters}

<p>Enables a set of performance counters.  Disables enabled performance counters that are not
in the new set. Performance counters will also be automatically disabled on connection
close. Performance counter access must have been enabled using
EnablePerformanceCounterAccess before calling this method.</p>



#### Request {#Primary.EnablePerformanceCounters_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>counters</code></td>
            <td>
                <code><a class='link' href='#PerformanceCounterSet'>PerformanceCounterSet</a></code>
            </td>
        </tr>
</table>


### ExecuteCommand {#Primary.ExecuteCommand}

<p>Submits command buffers for execution on the hardware, with associated <code>resources</code>.
<code>resources</code> must refer to buffers that have been imported.
<code>wait_semaphores</code> and <code>signal_semaphores</code> must refer to events that have been imported.
<code>wait_semaphores</code> must all be signaled before execution begins, then are reset.
<code>signal_semaphores</code> will be signaled after the command buffer is completed.</p>



#### Request {#Primary.ExecuteCommand_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>context_id</code></td>
            <td>
                <code><a class='link' href='#ContextId'>ContextId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>resources</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BufferRange'>BufferRange</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>command_buffers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CommandBuffer'>CommandBuffer</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>wait_semaphores</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ObjectId'>ObjectId</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>signal_semaphores</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ObjectId'>ObjectId</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#CommandBufferFlags'>CommandBufferFlags</a></code>
            </td>
        </tr>
</table>


### ExecuteInlineCommands {#Primary.ExecuteInlineCommands}

<p>Submits a series of commands for execution on the hardware without using a command buffer.
The number of commands sent should be calculated so that the total message size is less than
MAX_INLINE_COMMANDS_DATA_SIZE.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>



#### Request {#Primary.ExecuteInlineCommands_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>context_id</code></td>
            <td>
                <code><a class='link' href='#ContextId'>ContextId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>commands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InlineCommand'>InlineCommand</a>&gt;</code>
            </td>
        </tr>
</table>


### Flush {#Primary.Flush}

<p>Incurs a round-trip to the system driver, used to ensure all previous messages have been
observed, but not necessarily completed.</p>



#### Request {#Primary.Flush_Request}

&lt;EMPTY&gt;


#### Response {#Primary.Flush_Response}

&lt;EMPTY&gt;

### ImportObject {#Primary.ImportObject}

<p>Imports an object for use in the system driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>



#### Request {#Primary.ImportObject_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PrimaryImportObjectRequest'>PrimaryImportObjectRequest</a></code>
            </td>
        </tr>
</table>


### IsPerformanceCounterAccessAllowed {#Primary.IsPerformanceCounterAccessAllowed}

<p>Returns true if any EnablePerformanceCounterAccess message has succeeded.</p>



#### Request {#Primary.IsPerformanceCounterAccessAllowed_Request}

&lt;EMPTY&gt;


#### Response {#Primary.IsPerformanceCounterAccessAllowed_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>

### MapBuffer {#Primary.MapBuffer}

<p>Maps a page range onto the hardware in the connection's address space at address <code>hw_va</code>.
<code>flags</code> is a set of flags from MapFlags that specify how the hardware can access the buffer.</p>



#### Request {#Primary.MapBuffer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PrimaryMapBufferRequest'>PrimaryMapBufferRequest</a></code>
            </td>
        </tr>
</table>


### OnNotifyMemoryImported {#Primary.OnNotifyMemoryImported}

<p>Indicates the given number of buffer memory bytes were imported by the server.
The caller should limit the amount of memory from inflight ImportBuffer messages:
(bytes sent - server imported) &lt;= MaxBytes (see QueryId::MAXIMUM_INFLIGHT_PARAMS).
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
        </tr>
</table>

### OnNotifyMessagesConsumed {#Primary.OnNotifyMessagesConsumed}

<p>Indicates the given number of messages were consumed by the server.
The caller should limit the number of inflight messages:
(messages sent - server consumed) &lt;= MaxMessages (see QueryId::MAXIMUM_INFLIGHT_PARAMS).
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
        </tr>
</table>

### ReleaseObject {#Primary.ReleaseObject}

<p>Destroys the object with <code>object_id</code> within this connection.</p>



#### Request {#Primary.ReleaseObject_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>object_id</code></td>
            <td>
                <code><a class='link' href='#ObjectId'>ObjectId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>object_type</code></td>
            <td>
                <code><a class='link' href='#ObjectType'>ObjectType</a></code>
            </td>
        </tr>
</table>


### ReleasePerformanceCounterBufferPool {#Primary.ReleasePerformanceCounterBufferPool}

<p>Releases a pool of performance counter buffers. Performance counter access must have been
enabled using EnablePerformanceCounterAccess before calling this method.</p>



#### Request {#Primary.ReleasePerformanceCounterBufferPool_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pool_id</code></td>
            <td>
                <code><a class='link' href='#PerformanceCounterPoolId'>PerformanceCounterPoolId</a></code>
            </td>
        </tr>
</table>


### RemovePerformanceCounterBufferFromPool {#Primary.RemovePerformanceCounterBufferFromPool}

<p>Removes every offset of a buffer from the pool. Once this method is finished being handled
on the server, no more dumps will be processed into this buffer. In-flight dumps into this
buffer may be lost.  Performance counter access must have been enabled using
EnablePerformanceCounterAccess before calling this method.</p>



#### Request {#Primary.RemovePerformanceCounterBufferFromPool_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pool_id</code></td>
            <td>
                <code><a class='link' href='#PerformanceCounterPoolId'>PerformanceCounterPoolId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>buffer_id</code></td>
            <td>
                <code><a class='link' href='#ObjectId'>ObjectId</a></code>
            </td>
        </tr>
</table>


### UnmapBuffer {#Primary.UnmapBuffer}

<p>Releases the mapping at address <code>hw_va</code> from the hardware for the given <code>buffer_id</code>.
Buffers will also be implicitly unmapped when released.</p>



#### Request {#Primary.UnmapBuffer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PrimaryUnmapBufferRequest'>PrimaryUnmapBufferRequest</a></code>
            </td>
        </tr>
</table>


## TestDevice {#TestDevice}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=133)*
<p>Additional device methods for the purposes of testing the MSD and should not be used by ICDs.
DEPRECATED: Please use TestDevice2.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span></div>


### Connect2 {#TestDevice.Connect2}

<p>Creates a connection to the device comprised of two IPC channels.
The primary channel is for the Primary protocol (see below).  The notification channel is
used for vendor-specific messages which are sent only in the reverse (server-client)
direction, typically in response to client command completion.</p>



#### Request {#TestDevice.Connect2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>client_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>primary_channel</code></td>
            <td>
                <code>server_end:<a class='link' href='#Primary'>Primary</a></code>
            </td>
        </tr>
        <tr>
            <td><code>notification_channel</code></td>
            <td>
                <code>server_end:<a class='link' href='#Notification'>Notification</a></code>
            </td>
        </tr>
</table>


### DumpState {#TestDevice.DumpState}

<p>Dumps driver and hardware state to the log.</p>



#### Request {#TestDevice.DumpState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dump_type</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


### GetIcdList {#TestDevice.GetIcdList}

<p>Returns a list of ICDs that can be used with this Magma device. The list is sorted in
descending order of preference.</p>



#### Request {#TestDevice.GetIcdList_Request}

&lt;EMPTY&gt;


#### Response {#TestDevice.GetIcdList_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>icd_list</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#IcdInfo'>IcdInfo</a>&gt;:8</code>
            </td>
        </tr>
</table>

### GetUnitTestStatus {#TestDevice.GetUnitTestStatus}




#### Request {#TestDevice.GetUnitTestStatus_Request}

&lt;EMPTY&gt;


#### Response {#TestDevice.GetUnitTestStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>

### Query {#TestDevice.Query}

<p>On success, returns a result either in a buffer or a simple value.</p>



#### Request {#TestDevice.Query_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>query_id</code></td>
            <td>
                <code><a class='link' href='#QueryId'>QueryId</a></code>
            </td>
        </tr>
</table>


#### Response {#TestDevice.Query_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Query_Result'>Device_Query_Result</a></code>
            </td>
        </tr>
</table>

## TestDevice2 {#TestDevice2}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=660)*
<p>Additional methods for reporting tests run in the MSD.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetUnitTestStatus {#TestDevice2.GetUnitTestStatus}




#### Request {#TestDevice2.GetUnitTestStatus_Request}

&lt;EMPTY&gt;


#### Response {#TestDevice2.GetUnitTestStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### BufferRange  {#BufferRange data-text="BufferRange"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=241)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BufferRange.buffer_id">
            <td><code>buffer_id</code></td>
            <td>
                <code><a class='link' href='#ObjectId'>ObjectId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BufferRange.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BufferRange.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CommandBuffer  {#CommandBuffer data-text="CommandBuffer"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=215)*
<p>A command buffer may be used to pass hardware instructions in a shared buffer (VMO).</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CommandBuffer.resource_index">
            <td><code>resource_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Index of the resource containing instructions to start the command buffer.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CommandBuffer.start_offset">
            <td><code>start_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Starting offset within the resource.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### DebugUtils_SetPowerState_Response  {#DebugUtils_SetPowerState_Response data-text="DebugUtils_SetPowerState_Response"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=634)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DebugUtils_SetPowerState_Response.time_in_ns">
            <td><code>time_in_ns</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The time taken to complete the power state transition, in nanoseconds.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### PowerElementProvider_GetPowerGoals_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerElementProvider_GetPowerGoals_Response data-text="PowerElementProvider_GetPowerGoals_Response"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=584)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PowerElementProvider_GetPowerGoals_Response.goals">
            <td><code>goals</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PowerGoal'>PowerGoal</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### BufferOp [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BufferOp data-text="BufferOp"}
Type: <code>uint32</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=178)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BufferOp.POPULATE_TABLES">
<td><h3 id="BufferOp.POPULATE_TABLES" class="add-link hide-from-toc">POPULATE_TABLES</h3></td>
            <td><code>1</code></td>
            <td><p>Populate the hardware page tables with the pages mapped in this range, committing pages
as needed. This is not needed for allocations mapped GROWABLE, since the page tables will
be populated on demand.</p>
</td>
        </tr>
        <tr id="BufferOp.DEPOPULATE_TABLES">
<td><h3 id="BufferOp.DEPOPULATE_TABLES" class="add-link hide-from-toc">DEPOPULATE_TABLES</h3></td>
            <td><code>2</code></td>
            <td><p>Depopulate page table mappings for this range. This prevents the hardware from accessing
pages in that range, but the pages retain their contents.</p>
</td>
        </tr>
</table>

### ObjectType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ObjectType data-text="ObjectType"}
Type: <code>uint32</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=153)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ObjectType.BUFFER">
<td><h3 id="ObjectType.BUFFER" class="add-link hide-from-toc">BUFFER</h3></td>
            <td><code>11</code></td>
            <td><p>A memory object backeed by a Zircon VMO.</p>
</td>
        </tr>
        <tr id="ObjectType.SEMAPHORE">
<td><h3 id="ObjectType.SEMAPHORE" class="add-link hide-from-toc">SEMAPHORE</h3></td>
            <td><code>12</code></td>
            <td><p>A sync object backed by a Zircon event or counter.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>
</td>
        </tr>
</table>

### PowerGoalType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PowerGoalType data-text="PowerGoalType"}
Type: <code>uint64</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=557)*
<p>Each element of this enum represents a high-level goal of a specific power state.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PowerGoalType.ON_READY_FOR_WORK">
<td><h3 id="PowerGoalType.ON_READY_FOR_WORK" class="add-link hide-from-toc">ON_READY_FOR_WORK</h3></td>
            <td><code>1</code></td>
            <td><p>The hardware is powered on, but idle and ready to immediately process work.</p>
</td>
        </tr>
        <tr id="PowerGoalType.HIGH_PERFORMANCE">
<td><h3 id="PowerGoalType.HIGH_PERFORMANCE" class="add-link hide-from-toc">HIGH_PERFORMANCE</h3></td>
            <td><code>2</code></td>
            <td><p>The hardware is in a high-performance state for gaming or other intensive activities.</p>
</td>
        </tr>
        <tr id="PowerGoalType.SUSTAINED_PERFORMANCE">
<td><h3 id="PowerGoalType.SUSTAINED_PERFORMANCE" class="add-link hide-from-toc">SUSTAINED_PERFORMANCE</h3></td>
            <td><code>3</code></td>
            <td><p>The hardware is in a mode that provides a consistent level of performance for a long period
of time.</p>
</td>
        </tr>
</table>

### Priority [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Priority data-text="Priority"}
Type: <code>uint64</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=54)*
<p>Specified priorities. The hardware will attempt to allocate resources in favor
of higher priority tasks.
Requesting a priority above MEDIUM is only allowed for trusted clients.
MEDIUM is considered to be the default priority.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Priority.LOW">
<td><h3 id="Priority.LOW" class="add-link hide-from-toc">LOW</h3></td>
            <td><code>128</code></td>
            <td></td>
        </tr>
        <tr id="Priority.MEDIUM">
<td><h3 id="Priority.MEDIUM" class="add-link hide-from-toc">MEDIUM</h3></td>
            <td><code>256</code></td>
            <td></td>
        </tr>
        <tr id="Priority.HIGH">
<td><h3 id="Priority.HIGH" class="add-link hide-from-toc">HIGH</h3></td>
            <td><code>512</code></td>
            <td></td>
        </tr>
        <tr id="Priority.REALTIME">
<td><h3 id="Priority.REALTIME" class="add-link hide-from-toc">REALTIME</h3></td>
            <td><code>1024</code></td>
            <td></td>
        </tr>
</table>

### QueryId [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#QueryId data-text="QueryId"}
Type: <code>uint64</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=23)*
<p>Types of information about the hardware and driver that can be queried from the Magma system
driver. Vendor-specific ID numbers may be used, but those IDs will be listed elsewhere.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="QueryId.VENDOR_ID">
<td><h3 id="QueryId.VENDOR_ID" class="add-link hide-from-toc">VENDOR_ID</h3></td>
            <td><code>0</code></td>
            <td><p>Returns the hardware vendor ID (simple result) - should be the PCI ID of the hardware
vendor if possible, or the Khronos vendor ID otherwise.</p>
</td>
        </tr>
        <tr id="QueryId.DEVICE_ID">
<td><h3 id="QueryId.DEVICE_ID" class="add-link hide-from-toc">DEVICE_ID</h3></td>
            <td><code>1</code></td>
            <td><p>Returns the hardware device ID (simple result)</p>
</td>
        </tr>
        <tr id="QueryId.VENDOR_VERSION">
<td><h3 id="QueryId.VENDOR_VERSION" class="add-link hide-from-toc">VENDOR_VERSION</h3></td>
            <td><code>2</code></td>
            <td><p>Returns the version of the vendor interfaces supported by the system driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>
</td>
        </tr>
        <tr id="QueryId.IS_TOTAL_TIME_SUPPORTED">
<td><h3 id="QueryId.IS_TOTAL_TIME_SUPPORTED" class="add-link hide-from-toc">IS_TOTAL_TIME_SUPPORTED</h3></td>
            <td><code>3</code></td>
            <td><p>Returns true if MAGMA_QUERY_TOTAL_TIME is supported (simple result)</p>
</td>
        </tr>
        <tr id="QueryId.MAXIMUM_INFLIGHT_PARAMS">
<td><h3 id="QueryId.MAXIMUM_INFLIGHT_PARAMS" class="add-link hide-from-toc">MAXIMUM_INFLIGHT_PARAMS</h3></td>
            <td><code>5</code></td>
            <td><p>Upper 32bits: max inflight messages, lower 32bits: max inflight memory (MB) (simple result)</p>
</td>
        </tr>
        <tr id="QueryId.MAGMA_QUERY_TOTAL_TIME">
<td><h3 id="QueryId.MAGMA_QUERY_TOTAL_TIME" class="add-link hide-from-toc">MAGMA_QUERY_TOTAL_TIME</h3></td>
            <td><code>500</code></td>
            <td><p>Returns a struct magma_total_time_query_result (buffer result); see:
src/graphics/lib/magma/include/magma/magma_common_defs.h</p>
</td>
        </tr>
        <tr id="QueryId.VENDOR_QUERY_0">
<td><h3 id="QueryId.VENDOR_QUERY_0" class="add-link hide-from-toc">VENDOR_QUERY_0</h3></td>
            <td><code>10000</code></td>
            <td><p>Vendor specific query IDs start here</p>
</td>
        </tr>
</table>


## **TABLES**

### IcdInfo  {#IcdInfo data-text="IcdInfo"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=72)*
<p>Information about an ICD implementation that can be used with a Magma device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="IcdInfo.component_url">
<td><h3 id="IcdInfo.component_url" class="add-link hide-from-toc">1</h3></td>
            <td><code>component_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>URL of the component implementation that provides the ICD.</p>
</td>
        </tr>
        <tr id="IcdInfo.flags">
<td><h3 id="IcdInfo.flags" class="add-link hide-from-toc">2</h3></td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#IcdFlags'>IcdFlags</a></code>
            </td>
            <td><p>Flags describing the basic capabilities of the ICD, including what APIs it supports.</p>
</td>
        </tr>
</table>

### InlineCommand  {#InlineCommand data-text="InlineCommand"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=224)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InlineCommand.data">
<td><h3 id="InlineCommand.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="InlineCommand.semaphores">
<td><h3 id="InlineCommand.semaphores" class="add-link hide-from-toc">2</h3></td>
            <td><code>semaphores</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ObjectId'>ObjectId</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest  {#PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest data-text="PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=521)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest.trigger_id">
<td><h3 id="PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest.trigger_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>trigger_id</code></td>
            <td>
                <code><a class='link' href='#PerformanceCounterTriggerId'>PerformanceCounterTriggerId</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest.buffer_id">
<td><h3 id="PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest.buffer_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffer_id</code></td>
            <td>
                <code><a class='link' href='#ObjectId'>ObjectId</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest.buffer_offset">
<td><h3 id="PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest.buffer_offset" class="add-link hide-from-toc">3</h3></td>
            <td><code>buffer_offset</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest.timestamp">
<td><h3 id="PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest.timestamp" class="add-link hide-from-toc">4</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest.flags">
<td><h3 id="PerformanceCounterEventsOnPerformanceCounterReadCompletedRequest.flags" class="add-link hide-from-toc">5</h3></td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#ResultFlags'>ResultFlags</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
</table>

### PowerElementProviderGetClockSpeedLevelRequest  {#PowerElementProviderGetClockSpeedLevelRequest data-text="PowerElementProviderGetClockSpeedLevelRequest"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=591)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerElementProviderGetClockSpeedLevelRequest.hz">
<td><h3 id="PowerElementProviderGetClockSpeedLevelRequest.hz" class="add-link hide-from-toc">1</h3></td>
            <td><code>hz</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Required. The target frequency.</p>
</td>
        </tr>
        <tr id="PowerElementProviderGetClockSpeedLevelRequest.allow_max">
<td><h3 id="PowerElementProviderGetClockSpeedLevelRequest.allow_max" class="add-link hide-from-toc">2</h3></td>
            <td><code>allow_max</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true and <code>hz</code> is greater than the maximum clock frequency, then the level
corresponding to the greatest supported frequency will be returned. If not true (or not
specified), this call will return <code>ZX_ERR_OUT_OF_RANGE</code> if <code>hz</code> is greater than the
maximum clock frequency.</p>
</td>
        </tr>
</table>

### PowerElementProviderSetClockLimitRequest  {#PowerElementProviderSetClockLimitRequest data-text="PowerElementProviderSetClockLimitRequest"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=615)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerElementProviderSetClockLimitRequest.hz">
<td><h3 id="PowerElementProviderSetClockLimitRequest.hz" class="add-link hide-from-toc">1</h3></td>
            <td><code>hz</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Required. The target frequency</p>
</td>
        </tr>
</table>

### PowerElementProvider_GetClockSpeedLevel_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerElementProvider_GetClockSpeedLevel_Response data-text="PowerElementProvider_GetClockSpeedLevel_Response"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=599)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerElementProvider_GetClockSpeedLevel_Response.token">
<td><h3 id="PowerElementProvider_GetClockSpeedLevel_Response.token" class="add-link hide-from-toc">1</h3></td>
            <td><code>token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>Required. The fuchsia.power.broker.DependencyToken that must be leased.</p>
</td>
        </tr>
        <tr id="PowerElementProvider_GetClockSpeedLevel_Response.level">
<td><h3 id="PowerElementProvider_GetClockSpeedLevel_Response.level" class="add-link hide-from-toc">2</h3></td>
            <td><code>level</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Required. The level to lease <code>token</code> at.</p>
</td>
        </tr>
        <tr id="PowerElementProvider_GetClockSpeedLevel_Response.actual_hz">
<td><h3 id="PowerElementProvider_GetClockSpeedLevel_Response.actual_hz" class="add-link hide-from-toc">3</h3></td>
            <td><code>actual_hz</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Required. The target frequency that the level represents. If <code>allow_max==false' (or  allow_max isn't set) then this must be &gt;= </code>hz<code>; otherwise, it can be any value relative  to </code>hz`.</p>
</td>
        </tr>
</table>

### PowerElementProvider_SetClockLimit_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerElementProvider_SetClockLimit_Response data-text="PowerElementProvider_SetClockLimit_Response"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=618)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerElementProvider_SetClockLimit_Response.handle">
<td><h3 id="PowerElementProvider_SetClockLimit_Response.handle" class="add-link hide-from-toc">1</h3></td>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>Required. A handle representing this request; the clock limit will be honored as long as
the handle is open.</p>
</td>
        </tr>
        <tr id="PowerElementProvider_SetClockLimit_Response.actual_hz">
<td><h3 id="PowerElementProvider_SetClockLimit_Response.actual_hz" class="add-link hide-from-toc">2</h3></td>
            <td><code>actual_hz</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Required. The actual frequency the clock is limited to. This may be more or less than
<code>hz</code>.</p>
</td>
        </tr>
</table>

### PowerGoal [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerGoal data-text="PowerGoal"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=570)*
<p>This table represents a specific power goal. The client must acquire a lease on the token to
activate the state.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerGoal.type">
<td><h3 id="PowerGoal.type" class="add-link hide-from-toc">1</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#PowerGoalType'>PowerGoalType</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="PowerGoal.token">
<td><h3 id="PowerGoal.token" class="add-link hide-from-toc">2</h3></td>
            <td><code>token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>Required. The fuchsia.power.broker.DependencyToken that must be leased at level 1 to achieve
the goal.</p>
</td>
        </tr>
</table>

### PrimaryCreateBufferRequest  {#PrimaryCreateBufferRequest data-text="PrimaryCreateBufferRequest"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=388)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PrimaryCreateBufferRequest.size">
<td><h3 id="PrimaryCreateBufferRequest.size" class="add-link hide-from-toc">1</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Required. The requested size in bytes; the actual size may be larger.</p>
</td>
        </tr>
        <tr id="PrimaryCreateBufferRequest.object_id">
<td><h3 id="PrimaryCreateBufferRequest.object_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>object_id</code></td>
            <td>
                <code><a class='link' href='#ObjectId'>ObjectId</a></code>
            </td>
            <td><p>Required. The id used to refer to the buffer in this connection.</p>
</td>
        </tr>
        <tr id="PrimaryCreateBufferRequest.flags">
<td><h3 id="PrimaryCreateBufferRequest.flags" class="add-link hide-from-toc">3</h3></td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#CreateBufferFlags'>CreateBufferFlags</a></code>
            </td>
            <td><p>Optional.</p>
</td>
        </tr>
</table>

### PrimaryImportObjectRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PrimaryImportObjectRequest data-text="PrimaryImportObjectRequest"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=267)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PrimaryImportObjectRequest.object">
<td><h3 id="PrimaryImportObjectRequest.object" class="add-link hide-from-toc">1</h3></td>
            <td><code>object</code></td>
            <td>
                <code><a class='link' href='#Object'>Object</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="PrimaryImportObjectRequest.object_type">
<td><h3 id="PrimaryImportObjectRequest.object_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>object_type</code></td>
            <td>
                <code><a class='link' href='#ObjectType'>ObjectType</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="PrimaryImportObjectRequest.object_id">
<td><h3 id="PrimaryImportObjectRequest.object_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>object_id</code></td>
            <td>
                <code><a class='link' href='#ObjectId'>ObjectId</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="PrimaryImportObjectRequest.flags">
<td><h3 id="PrimaryImportObjectRequest.flags" class="add-link hide-from-toc">4</h3></td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#ImportFlags'>ImportFlags</a></code>
            </td>
            <td><p>Optional</p>
</td>
        </tr>
</table>

### PrimaryMapBufferRequest  {#PrimaryMapBufferRequest data-text="PrimaryMapBufferRequest"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=347)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PrimaryMapBufferRequest.hw_va">
<td><h3 id="PrimaryMapBufferRequest.hw_va" class="add-link hide-from-toc">1</h3></td>
            <td><code>hw_va</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="PrimaryMapBufferRequest.range">
<td><h3 id="PrimaryMapBufferRequest.range" class="add-link hide-from-toc">2</h3></td>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#BufferRange'>BufferRange</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="PrimaryMapBufferRequest.flags">
<td><h3 id="PrimaryMapBufferRequest.flags" class="add-link hide-from-toc">3</h3></td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#MapFlags'>MapFlags</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PrimaryUnmapBufferRequest  {#PrimaryUnmapBufferRequest data-text="PrimaryUnmapBufferRequest"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=359)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PrimaryUnmapBufferRequest.hw_va">
<td><h3 id="PrimaryUnmapBufferRequest.hw_va" class="add-link hide-from-toc">1</h3></td>
            <td><code>hw_va</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="PrimaryUnmapBufferRequest.buffer_id">
<td><h3 id="PrimaryUnmapBufferRequest.buffer_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffer_id</code></td>
            <td>
                <code><a class='link' href='#ObjectId'>ObjectId</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
</table>

### Primary_CreateBuffer_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Primary_CreateBuffer_Response data-text="Primary_CreateBuffer_Response"}


*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=397)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Primary_CreateBuffer_Response.buffer">
<td><h3 id="Primary_CreateBuffer_Response.buffer" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Required. A duplicate of the system driver's handle to the buffer's VMO, with the same
rights.</p>
</td>
        </tr>
</table>


## **UNIONS**

### DebugUtils_SetPowerState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DebugUtils_SetPowerState_Result data-text="DebugUtils_SetPowerState_Result"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=634)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugUtils_SetPowerState_Result.response">
<td><h3 id="DebugUtils_SetPowerState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DebugUtils_SetPowerState_Response'>DebugUtils_SetPowerState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugUtils_SetPowerState_Result.err">
<td><h3 id="DebugUtils_SetPowerState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Query_Response [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_Query_Response data-text="Device_Query_Response"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=89)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Query_Response.simple_result">
<td><h3 id="Device_Query_Response.simple_result" class="add-link hide-from-toc">1</h3></td>
            <td><code>simple_result</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Query_Response.buffer_result">
<td><h3 id="Device_Query_Response.buffer_result" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffer_result</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Query_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Device_Query_Result data-text="Device_Query_Result"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=89)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Query_Result.response">
<td><h3 id="Device_Query_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Query_Response'>Device_Query_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Query_Result.err">
<td><h3 id="Device_Query_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Object [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Object data-text="Object"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=142)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Object.semaphore">
<td><h3 id="Object.semaphore" class="add-link hide-from-toc">1</h3></td>
            <td><code>semaphore</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Object.buffer">
<td><h3 id="Object.buffer" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Object.vmo_semaphore">
<td><h3 id="Object.vmo_semaphore" class="add-link hide-from-toc">3</h3></td>
            <td><code>vmo_semaphore</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span></div>
</td>
        </tr>
        <tr id="Object.counter_semaphore">
<td><h3 id="Object.counter_semaphore" class="add-link hide-from-toc">4</h3></td>
            <td><code>counter_semaphore</code></td>
            <td>
                <code>handle&lt;counter&gt;</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### PowerElementProvider_GetClockSpeedLevel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerElementProvider_GetClockSpeedLevel_Result data-text="PowerElementProvider_GetClockSpeedLevel_Result"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=599)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerElementProvider_GetClockSpeedLevel_Result.response">
<td><h3 id="PowerElementProvider_GetClockSpeedLevel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PowerElementProvider_GetClockSpeedLevel_Response'>PowerElementProvider_GetClockSpeedLevel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElementProvider_GetClockSpeedLevel_Result.err">
<td><h3 id="PowerElementProvider_GetClockSpeedLevel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElementProvider_GetClockSpeedLevel_Result.framework_err">
<td><h3 id="PowerElementProvider_GetClockSpeedLevel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PowerElementProvider_GetPowerGoals_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerElementProvider_GetPowerGoals_Result data-text="PowerElementProvider_GetPowerGoals_Result"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=584)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerElementProvider_GetPowerGoals_Result.response">
<td><h3 id="PowerElementProvider_GetPowerGoals_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PowerElementProvider_GetPowerGoals_Response'>PowerElementProvider_GetPowerGoals_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElementProvider_GetPowerGoals_Result.framework_err">
<td><h3 id="PowerElementProvider_GetPowerGoals_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### PowerElementProvider_SetClockLimit_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerElementProvider_SetClockLimit_Result data-text="PowerElementProvider_SetClockLimit_Result"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=618)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerElementProvider_SetClockLimit_Result.response">
<td><h3 id="PowerElementProvider_SetClockLimit_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PowerElementProvider_SetClockLimit_Response'>PowerElementProvider_SetClockLimit_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElementProvider_SetClockLimit_Result.err">
<td><h3 id="PowerElementProvider_SetClockLimit_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElementProvider_SetClockLimit_Result.framework_err">
<td><h3 id="PowerElementProvider_SetClockLimit_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Primary_CreateBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Primary_CreateBuffer_Result data-text="Primary_CreateBuffer_Result"}
*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=397)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Primary_CreateBuffer_Result.response">
<td><h3 id="Primary_CreateBuffer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Primary_CreateBuffer_Response'>Primary_CreateBuffer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Primary_CreateBuffer_Result.err">
<td><h3 id="Primary_CreateBuffer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### CommandBufferFlags [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CommandBufferFlags data-text="CommandBufferFlags"}
Type: <code>uint64</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=209)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CommandBufferFlags.VENDOR_FLAG_0">
<td><h3 id="CommandBufferFlags.VENDOR_FLAG_0" class="add-link hide-from-toc">VENDOR_FLAG_0</h3></td>
            <td>65536</td>
            <td><p>Vendor specific definitions start here</p>
</td>
        </tr>
</table>

### CreateBufferFlags [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CreateBufferFlags data-text="CreateBufferFlags"}
Type: <code>uint64</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=173)*
<p>Flags for buffers created by the system driver with CreateBuffer.
MAGMA_BUFFER_FLAG_REMOTE_ALLOCATION is client-side only: it selects CreateBuffer and isn't sent.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CreateBufferFlags.VENDOR_FLAG_0">
<td><h3 id="CreateBufferFlags.VENDOR_FLAG_0" class="add-link hide-from-toc">VENDOR_FLAG_0</h3></td>
            <td>65536</td>
            <td><p>Vendor specific definitions start here</p>
</td>
        </tr>
</table>

### IcdFlags [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#IcdFlags data-text="IcdFlags"}
Type: <code>uint32</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=64)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="IcdFlags.SUPPORTS_VULKAN">
<td><h3 id="IcdFlags.SUPPORTS_VULKAN" class="add-link hide-from-toc">SUPPORTS_VULKAN</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="IcdFlags.SUPPORTS_OPENCL">
<td><h3 id="IcdFlags.SUPPORTS_OPENCL" class="add-link hide-from-toc">SUPPORTS_OPENCL</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="IcdFlags.SUPPORTS_MEDIA_CODEC_FACTORY">
<td><h3 id="IcdFlags.SUPPORTS_MEDIA_CODEC_FACTORY" class="add-link hide-from-toc">SUPPORTS_MEDIA_CODEC_FACTORY</h3></td>
            <td>4</td>
            <td></td>
        </tr>
</table>

### ImportFlags [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ImportFlags data-text="ImportFlags"}
Type: <code>uint64</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=166)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ImportFlags.SEMAPHORE_ONE_SHOT">
<td><h3 id="ImportFlags.SEMAPHORE_ONE_SHOT" class="add-link hide-from-toc">SEMAPHORE_ONE_SHOT</h3></td>
            <td>1</td>
            <td></td>
        </tr>
</table>

### MapFlags [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MapFlags data-text="MapFlags"}
Type: <code>uint64</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=197)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MapFlags.READ">
<td><h3 id="MapFlags.READ" class="add-link hide-from-toc">READ</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="MapFlags.WRITE">
<td><h3 id="MapFlags.WRITE" class="add-link hide-from-toc">WRITE</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="MapFlags.EXECUTE">
<td><h3 id="MapFlags.EXECUTE" class="add-link hide-from-toc">EXECUTE</h3></td>
            <td>4</td>
            <td></td>
        </tr>
        <tr id="MapFlags.GROWABLE">
<td><h3 id="MapFlags.GROWABLE" class="add-link hide-from-toc">GROWABLE</h3></td>
            <td>8</td>
            <td><p>Uncommitted pages may be comitted on a hardware fault. If this flag is not set, access
faults should cause an error.</p>
</td>
        </tr>
        <tr id="MapFlags.VENDOR_FLAG_0">
<td><h3 id="MapFlags.VENDOR_FLAG_0" class="add-link hide-from-toc">VENDOR_FLAG_0</h3></td>
            <td>65536</td>
            <td><p>Vendor specific definitions start here</p>
</td>
        </tr>
</table>

### ResultFlags [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ResultFlags data-text="ResultFlags"}
Type: <code>uint32</code>

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=235)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ResultFlags.DISCONTINUITY">
<td><h3 id="ResultFlags.DISCONTINUITY" class="add-link hide-from-toc">DISCONTINUITY</h3></td>
            <td>1</td>
            <td><p>This bit is set in result_flags if the performance counters missed some samples, e.g. due to
the hardware being in protected mode for part of the time.</p>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_ICD_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=62">MAX_ICD_COUNT</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of ICDs supported by a Magma system driver.</p>
</td>
        </tr>
        <tr id="MAX_INLINE_COMMANDS_DATA_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=195">MAX_INLINE_COMMANDS_DATA_SIZE</a></td>
                <td>
                    <code>2048</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The batch size used to send multiple inline commands in a single message.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ContextId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=247">ContextId</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="ObjectId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=163">ObjectId</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="PerformanceCounterPoolId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=233">PerformanceCounterPoolId</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>Performance counter pools contain byte ranges of buffers. Whenever a performance counter dump is
triggered, the driver removes a range from the pool, writes the performance counter values from
the hardware into it, then signals the client using OnPerformanceCounterReadCompleted. Pool IDs
are arbitrary uint64 values that are allocated by the client.</p>
</td>
        </tr>
        <tr id="PerformanceCounterSet">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=253">PerformanceCounterSet</a></td>
            <td>
                <code>vector</code>[<code>64</code>]</td>
            <td><p>Describes a set of performance counters. The exact meaning depends on the specific driver, but
often is a bitvector representing whether each performance counter is enabled or disabled.</p>
</td>
        </tr>
        <tr id="PerformanceCounterTriggerId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=249">PerformanceCounterTriggerId</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### DependencyInjectionService {#DependencyInjectionService data-text="DependencyInjectionService"}

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=550)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=551">device</a></td>
            <td>
                <code>fuchsia.gpu.magma/DependencyInjection</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### PerformanceCounterService {#PerformanceCounterService data-text="PerformanceCounterService"}

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=514)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="access">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=515">access</a></td>
            <td>
                <code>fuchsia.gpu.magma/PerformanceCounterAccess</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### PowerService {#PowerService data-text="PowerService"}

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=651)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=653">device</a></td>
            <td>
                <code>fuchsia.gpu.magma/CombinedDevice</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="power_element_provider">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=654">power_element_provider</a></td>
            <td>
                <code>fuchsia.gpu.magma/PowerElementProvider</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="debug_utils">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=655">debug_utils</a></td>
            <td>
                <code>fuchsia.gpu.magma/DebugUtils</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=641)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=642">device</a></td>
            <td>
                <code>fuchsia.gpu.magma/CombinedDevice</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### TestService {#TestService data-text="TestService"}

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=668)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=669">device</a></td>
            <td>
                <code>fuchsia.gpu.magma/CombinedDevice</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="test_device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=670">test_device</a></td>
            <td>
                <code>fuchsia.gpu.magma/TestDevice2</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### TrustedService {#TrustedService data-text="TrustedService"}

*Defined in [fuchsia.gpu.magma/magma.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=646)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.gpu.magma/magma.fidl;l=647">device</a></td>
            <td>
                <code>fuchsia.gpu.magma/CombinedDevice</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
