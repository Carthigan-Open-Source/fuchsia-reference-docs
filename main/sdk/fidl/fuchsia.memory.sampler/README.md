<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.memory.sampler

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>


## **PROTOCOLS**

## Sampler {#Sampler}
*Defined in [fuchsia.memory.sampler/sampler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=40)*
<p>Interface used to exfiltrate process allocation information.</p>


### RecordAllocation {#Sampler.RecordAllocation}

<p>Record an allocation.</p>



#### Request {#Sampler.RecordAllocation_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SamplerRecordAllocationRequest'>SamplerRecordAllocationRequest</a></code>
            </td>
        </tr>
</table>


### RecordDeallocation {#Sampler.RecordDeallocation}

<p>Record a deallocation.</p>



#### Request {#Sampler.RecordDeallocation_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SamplerRecordDeallocationRequest'>SamplerRecordDeallocationRequest</a></code>
            </td>
        </tr>
</table>


### SetProcessInfo {#Sampler.SetProcessInfo}

<p>Communicate relevant process information to facilitate symbolization.</p>
<p>If called several times, the last <code>process_name</code> prevails, but the
<code>module_map</code> is added to the existing map for the process. If a client
needs to send a <code>module_map</code> that does not fit in a single message, they
can split it and send it across several messages.</p>



#### Request {#Sampler.SetProcessInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SamplerSetProcessInfoRequest'>SamplerSetProcessInfoRequest</a></code>
            </td>
        </tr>
</table>





## **TABLES**

### ExecutableSegment  {#ExecutableSegment data-text="ExecutableSegment"}


*Defined in [fuchsia.memory.sampler/sampler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=23)*
<p>Address region that corresponds to an executable segment in an ELF module.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ExecutableSegment.start_address">
<td><h3 id="ExecutableSegment.start_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>start_address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Start of the region as mapped in memory.</p>
</td>
        </tr>
        <tr id="ExecutableSegment.size">
<td><h3 id="ExecutableSegment.size" class="add-link hide-from-toc">2</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of the range of addresses that are part of the region.</p>
</td>
        </tr>
        <tr id="ExecutableSegment.relative_address">
<td><h3 id="ExecutableSegment.relative_address" class="add-link hide-from-toc">3</h3></td>
            <td><code>relative_address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset of the region in the ELF binary before loading.</p>
</td>
        </tr>
</table>

### ModuleMap  {#ModuleMap data-text="ModuleMap"}


*Defined in [fuchsia.memory.sampler/sampler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=15)*
<p>Information necessary for the symbolization of a module.
Represents the subset of an ELF module relevant for the purposes of
the profiler. The main use case for this map is the symbolization of stack traces.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ModuleMap.build_id">
<td><h3 id="ModuleMap.build_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>build_id</code></td>
            <td>
                <code>vector&lt;uint8&gt;:20</code>
            </td>
            <td><p>Build ID, a string which uniquely identifies a module build.</p>
</td>
        </tr>
        <tr id="ModuleMap.executable_segments">
<td><h3 id="ModuleMap.executable_segments" class="add-link hide-from-toc">2</h3></td>
            <td><code>executable_segments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ExecutableSegment'>ExecutableSegment</a>&gt;</code>
            </td>
            <td><p>Collection of executable segments.</p>
</td>
        </tr>
</table>

### SamplerRecordAllocationRequest  {#SamplerRecordAllocationRequest data-text="SamplerRecordAllocationRequest"}


*Defined in [fuchsia.memory.sampler/sampler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=42)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SamplerRecordAllocationRequest.address">
<td><h3 id="SamplerRecordAllocationRequest.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the allocation, to uniquely identify it.</p>
</td>
        </tr>
        <tr id="SamplerRecordAllocationRequest.stack_trace">
<td><h3 id="SamplerRecordAllocationRequest.stack_trace" class="add-link hide-from-toc">2</h3></td>
            <td><code>stack_trace</code></td>
            <td>
                <code><a class='link' href='#StackTrace'>StackTrace</a></code>
            </td>
            <td><p>Stack frames collected at the allocation point.</p>
<p>A client is free to truncate their stack traces to a size below the
maximum size of a message that can be sent over the channel. If a
client sends a StackTrace that causes to exceed the maximum size of
the message, then the record will be dropped until RFC-0196 is
implemented.</p>
</td>
        </tr>
        <tr id="SamplerRecordAllocationRequest.size">
<td><h3 id="SamplerRecordAllocationRequest.size" class="add-link hide-from-toc">3</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size (in bytes) of this allocation.</p>
</td>
        </tr>
</table>

### SamplerRecordDeallocationRequest  {#SamplerRecordDeallocationRequest data-text="SamplerRecordDeallocationRequest"}


*Defined in [fuchsia.memory.sampler/sampler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=57)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SamplerRecordDeallocationRequest.address">
<td><h3 id="SamplerRecordDeallocationRequest.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the deallocation, to uniquely identify it.</p>
</td>
        </tr>
        <tr id="SamplerRecordDeallocationRequest.stack_trace">
<td><h3 id="SamplerRecordDeallocationRequest.stack_trace" class="add-link hide-from-toc">2</h3></td>
            <td><code>stack_trace</code></td>
            <td>
                <code><a class='link' href='#StackTrace'>StackTrace</a></code>
            </td>
            <td><p>Stack frames collected at the deallocation point.</p>
<p>A client is free to truncate their stack traces to a size below the
maximum size of a message that can be sent over the channel. If a
client sends a StackTrace that causes to exceed the maximum size of
the message, then the record will be dropped until RFC-0196 is
implemented.</p>
</td>
        </tr>
</table>

### SamplerSetProcessInfoRequest  {#SamplerSetProcessInfoRequest data-text="SamplerSetProcessInfoRequest"}


*Defined in [fuchsia.memory.sampler/sampler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=75)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SamplerSetProcessInfoRequest.process_name">
<td><h3 id="SamplerSetProcessInfoRequest.process_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>process_name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>Name of the instrumented process.</p>
</td>
        </tr>
        <tr id="SamplerSetProcessInfoRequest.module_map">
<td><h3 id="SamplerSetProcessInfoRequest.module_map" class="add-link hide-from-toc">2</h3></td>
            <td><code>module_map</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ModuleMap'>ModuleMap</a>&gt;</code>
            </td>
            <td><p>Current module layout, for symbolization.</p>
</td>
        </tr>
</table>

### StackTrace  {#StackTrace data-text="StackTrace"}


*Defined in [fuchsia.memory.sampler/sampler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=33)*
<p>A stack trace, as a collection of stack frames.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StackTrace.stack_frames">
<td><h3 id="StackTrace.stack_frames" class="add-link hide-from-toc">1</h3></td>
            <td><code>stack_frames</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td><p>Ordered vector of frame pointers, from the narrower to the wider location.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="BUILD_ID_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=10">BUILD_ID_BYTES</a></td>
                <td>
                    <code>20</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>A build ID is a 20 bytes long sequence.</p>
</td>
        </tr>
</table>
