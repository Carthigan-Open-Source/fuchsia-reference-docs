<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.memory.sampler

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>


## **PROTOCOLS**

## Sampler {#Sampler}
*Defined in [fuchsia.memory.sampler/sampler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=66)*
<p>Interface used to exfiltrate process allocation information.</p>


### RecordAllocation {#Sampler.RecordAllocation}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Sampler.RecordAllocation_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RecordAllocationEvent'>RecordAllocationEvent</a></code>
            </td>
        </tr>
</table>


### RecordDeallocation {#Sampler.RecordDeallocation}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Sampler.RecordDeallocation_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RecordDeallocationEvent'>RecordDeallocationEvent</a></code>
            </td>
        </tr>
</table>


### SetProcessInfo {#Sampler.SetProcessInfo}

<p>Communicate relevant process information to facilitate symbolization.</p>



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


### SetSharedSocket {#Sampler.SetSharedSocket}

<p>Provide a socket for sending allocation records.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Sampler.SetSharedSocket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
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

### RecordAllocationEvent  {#RecordAllocationEvent data-text="RecordAllocationEvent"}


*Defined in [fuchsia.memory.sampler/sampler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=39)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RecordAllocationEvent.address">
<td><h3 id="RecordAllocationEvent.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the allocation, to uniquely identify it.</p>
</td>
        </tr>
        <tr id="RecordAllocationEvent.stack_trace">
<td><h3 id="RecordAllocationEvent.stack_trace" class="add-link hide-from-toc">2</h3></td>
            <td><code>stack_trace</code></td>
            <td>
                <code><a class='link' href='#StackTrace'>StackTrace</a></code>
            </td>
            <td><p>Stack frames collected at the allocation point.</p>
</td>
        </tr>
        <tr id="RecordAllocationEvent.size">
<td><h3 id="RecordAllocationEvent.size" class="add-link hide-from-toc">3</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size (in bytes) of this allocation.</p>
</td>
        </tr>
        <tr id="RecordAllocationEvent.sampling_interval_bytes">
<td><h3 id="RecordAllocationEvent.sampling_interval_bytes" class="add-link hide-from-toc">4</h3></td>
            <td><code>sampling_interval_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The sampling interval in effect when this allocation was sampled.</p>
</td>
        </tr>
</table>

### RecordDeallocationEvent  {#RecordDeallocationEvent data-text="RecordDeallocationEvent"}


*Defined in [fuchsia.memory.sampler/sampler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=51)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RecordDeallocationEvent.address">
<td><h3 id="RecordDeallocationEvent.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the deallocation, to uniquely identify it.</p>
</td>
        </tr>
        <tr id="RecordDeallocationEvent.stack_trace">
<td><h3 id="RecordDeallocationEvent.stack_trace" class="add-link hide-from-toc">2</h3></td>
            <td><code>stack_trace</code></td>
            <td>
                <code><a class='link' href='#StackTrace'>StackTrace</a></code>
            </td>
            <td><p>Stack frames collected at the deallocation point.</p>
</td>
        </tr>
</table>

### SamplerSetProcessInfoRequest  {#SamplerSetProcessInfoRequest data-text="SamplerSetProcessInfoRequest"}


*Defined in [fuchsia.memory.sampler/sampler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=89)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SamplerSetProcessInfoRequest.process_name">
<td><h3 id="SamplerSetProcessInfoRequest.process_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>process_name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td></td>
        </tr>
        <tr id="SamplerSetProcessInfoRequest.module_map">
<td><h3 id="SamplerSetProcessInfoRequest.module_map" class="add-link hide-from-toc">2</h3></td>
            <td><code>module_map</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ModuleMap'>ModuleMap</a>&gt;</code>
            </td>
            <td></td>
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


## **UNIONS**

### SamplerDatagram [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SamplerDatagram data-text="SamplerDatagram"}
*Defined in [fuchsia.memory.sampler/sampler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.sampler/sampler.fidl;l=59)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SamplerDatagram.record_allocation">
<td><h3 id="SamplerDatagram.record_allocation" class="add-link hide-from-toc">1</h3></td>
            <td><code>record_allocation</code></td>
            <td>
                <code><a class='link' href='#RecordAllocationEvent'>RecordAllocationEvent</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SamplerDatagram.record_deallocation">
<td><h3 id="SamplerDatagram.record_deallocation" class="add-link hide-from-toc">2</h3></td>
            <td><code>record_deallocation</code></td>
            <td>
                <code><a class='link' href='#RecordDeallocationEvent'>RecordDeallocationEvent</a></code>
            </td>
            <td></td>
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
