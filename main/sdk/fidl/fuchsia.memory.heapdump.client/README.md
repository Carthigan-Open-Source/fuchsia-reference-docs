<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.memory.heapdump.client

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>


## **PROTOCOLS**

## Collector {#Collector}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=213)*
<p>Protocol to request and retrieve memory profiles.</p>


### DownloadStoredSnapshot {#Collector.DownloadStoredSnapshot}

<p>Retrieves a stored snapshot.</p>



#### Request {#Collector.DownloadStoredSnapshot_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CollectorDownloadStoredSnapshotRequest'>CollectorDownloadStoredSnapshotRequest</a></code>
            </td>
        </tr>
</table>


### ListStoredSnapshots {#Collector.ListStoredSnapshots}

<p>Retrieves the list of all the available stored snapshots.</p>



#### Request {#Collector.ListStoredSnapshots_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CollectorListStoredSnapshotsRequest'>CollectorListStoredSnapshotsRequest</a></code>
            </td>
        </tr>
</table>


### TakeLiveSnapshot {#Collector.TakeLiveSnapshot}

<p>Obtains a snapshot of the current live allocations in an instrumented process.</p>



#### Request {#Collector.TakeLiveSnapshot_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CollectorTakeLiveSnapshotRequest'>CollectorTakeLiveSnapshotRequest</a></code>
            </td>
        </tr>
</table>


## SnapshotReceiver {#SnapshotReceiver}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=164)*
<p>Protocol to transmit snapshot(s) as a stream of elements.</p>


### Batch {#SnapshotReceiver.Batch}

<p>Delivers a batch of snapshot elements.</p>
<p>It will be called for each batch of elements, and finally with an empty
batch to indicate that all data has been sent.</p>
<p>If <code>multi_process</code> was set to true, two extra batches will be sent to
enclose each snapshot:</p>
<ul>
<li>A batch with exactly one SnapshotHeader at the beginning.</li>
<li>An empty batch at the end.</li>
</ul>



#### Request {#SnapshotReceiver.Batch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>batch</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SnapshotElement'>SnapshotElement</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#SnapshotReceiver.Batch_Response}

&lt;EMPTY&gt;

### ReportError {#SnapshotReceiver.ReportError}

<p>Reports an error. No other batches or errors will follow.</p>



#### Request {#SnapshotReceiver.ReportError_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#CollectorError'>CollectorError</a></code>
            </td>
        </tr>
</table>


#### Response {#SnapshotReceiver.ReportError_Response}

&lt;EMPTY&gt;

## StoredSnapshotIterator {#StoredSnapshotIterator}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=202)*
<p>Protocol to retrieve a list of StoredSnapshots.</p>


### GetNext {#StoredSnapshotIterator.GetNext}

<p>Retrieves the next batch of StoredSnapshots elements.</p>
<p>An empty response signals the end of the list.</p>



#### Request {#StoredSnapshotIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#StoredSnapshotIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StoredSnapshotIterator_GetNext_Result'>StoredSnapshotIterator_GetNext_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### BuildId  {#BuildId data-text="BuildId"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=111)*
<p>An ELF build ID.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BuildId.value">
            <td><code>value</code></td>
            <td>
                <code>vector&lt;uint8&gt;:32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StoredSnapshotIterator_GetNext_Response  {#StoredSnapshotIterator_GetNext_Response data-text="StoredSnapshotIterator_GetNext_Response"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=206)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="StoredSnapshotIterator_GetNext_Response.batch">
            <td><code>batch</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StoredSnapshot'>StoredSnapshot</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### CollectorError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CollectorError data-text="CollectorError"}
Type: <code>uint32</code>

*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=15)*
<p>The reason why a method failed.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CollectorError.PROCESS_SELECTOR_UNSUPPORTED">
<td><h3 id="CollectorError.PROCESS_SELECTOR_UNSUPPORTED" class="add-link hide-from-toc">PROCESS_SELECTOR_UNSUPPORTED</h3></td>
            <td><code>1</code></td>
            <td><p>The given ProcessSelector value is not supported.</p>
</td>
        </tr>
        <tr id="CollectorError.PROCESS_SELECTOR_NO_MATCH">
<td><h3 id="CollectorError.PROCESS_SELECTOR_NO_MATCH" class="add-link hide-from-toc">PROCESS_SELECTOR_NO_MATCH</h3></td>
            <td><code>2</code></td>
            <td><p>The given ProcessSelector value does not match any process.</p>
</td>
        </tr>
        <tr id="CollectorError.PROCESS_SELECTOR_AMBIGUOUS">
<td><h3 id="CollectorError.PROCESS_SELECTOR_AMBIGUOUS" class="add-link hide-from-toc">PROCESS_SELECTOR_AMBIGUOUS</h3></td>
            <td><code>3</code></td>
            <td><p>The given ProcessSelector value matches more than one process but the requested operation
needs a unique match.</p>
</td>
        </tr>
        <tr id="CollectorError.LIVE_SNAPSHOT_FAILED">
<td><h3 id="CollectorError.LIVE_SNAPSHOT_FAILED" class="add-link hide-from-toc">LIVE_SNAPSHOT_FAILED</h3></td>
            <td><code>4</code></td>
            <td><p>Failed to take a live snapshot.</p>
</td>
        </tr>
        <tr id="CollectorError.STORED_SNAPSHOT_NOT_FOUND">
<td><h3 id="CollectorError.STORED_SNAPSHOT_NOT_FOUND" class="add-link hide-from-toc">STORED_SNAPSHOT_NOT_FOUND</h3></td>
            <td><code>5</code></td>
            <td><p>The requested StoredSnapshot does not exist.</p>
</td>
        </tr>
</table>


## **TABLES**

### Allocation  {#Allocation data-text="Allocation"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=57)*
<p>One or more allocated memory blocks.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Allocation.address">
<td><h3 id="Allocation.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the memory block.</p>
</td>
        </tr>
        <tr id="Allocation.size">
<td><h3 id="Allocation.size" class="add-link hide-from-toc">2</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total memory blocks size, in bytes.</p>
</td>
        </tr>
        <tr id="Allocation.stack_trace_key">
<td><h3 id="Allocation.stack_trace_key" class="add-link hide-from-toc">3</h3></td>
            <td><code>stack_trace_key</code></td>
            <td>
                <code><a class='link' href='#StackTraceKey'>StackTraceKey</a></code>
            </td>
            <td><p>Stack trace of the allocation site.</p>
</td>
        </tr>
        <tr id="Allocation.timestamp">
<td><h3 id="Allocation.timestamp" class="add-link hide-from-toc">4</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#InstantMono'>InstantMono</a></code>
            </td>
            <td><p>Allocation timestamp.</p>
</td>
        </tr>
        <tr id="Allocation.thread_info_key">
<td><h3 id="Allocation.thread_info_key" class="add-link hide-from-toc">5</h3></td>
            <td><code>thread_info_key</code></td>
            <td>
                <code><a class='link' href='#ThreadInfoKey'>ThreadInfoKey</a></code>
            </td>
            <td><p>Allocating thread.</p>
</td>
        </tr>
        <tr id="Allocation.count">
<td><h3 id="Allocation.count" class="add-link hide-from-toc">6</h3></td>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of allocated memory blocks that have been aggregated into this element.
1 by default.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
</table>

### BlockContents  {#BlockContents data-text="BlockContents"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=144)*
<p>The contents of an allocated memory block.</p>
<p>In order to avoid exceeding the channel's maximum message size, bigger blocks can be split in
chunks. Receivers should be prepared to handle multiple BlockContents with the same address and
reassemble them by concatenating their payloads. Each block's reassembled size always matches
the size field of the corresponding Allocation.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BlockContents.address">
<td><h3 id="BlockContents.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The address of the corresponding memory block.</p>
</td>
        </tr>
        <tr id="BlockContents.contents">
<td><h3 id="BlockContents.contents" class="add-link hide-from-toc">2</h3></td>
            <td><code>contents</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The payload.</p>
</td>
        </tr>
</table>

### CollectorDownloadStoredSnapshotRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CollectorDownloadStoredSnapshotRequest data-text="CollectorDownloadStoredSnapshotRequest"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=253)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CollectorDownloadStoredSnapshotRequest.snapshot_id">
<td><h3 id="CollectorDownloadStoredSnapshotRequest.snapshot_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>snapshot_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The identifier of the snapshot to be downloaded.</p>
<p>The list of the available snapshots can be retrieved with ListStoredSnapshots.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="CollectorDownloadStoredSnapshotRequest.receiver">
<td><h3 id="CollectorDownloadStoredSnapshotRequest.receiver" class="add-link hide-from-toc">2</h3></td>
            <td><code>receiver</code></td>
            <td>
                <code>client_end:<a class='link' href='#SnapshotReceiver'>SnapshotReceiver</a></code>
            </td>
            <td><p>Where the elements of the requested snapshot will be sent to.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### CollectorListStoredSnapshotsRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CollectorListStoredSnapshotsRequest data-text="CollectorListStoredSnapshotsRequest"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=242)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CollectorListStoredSnapshotsRequest.iterator">
<td><h3 id="CollectorListStoredSnapshotsRequest.iterator" class="add-link hide-from-toc">1</h3></td>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#StoredSnapshotIterator'>StoredSnapshotIterator</a></code>
            </td>
            <td><p>The server_end of the StoredSnapshotIterator that will be used to retrieve the results.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="CollectorListStoredSnapshotsRequest.process_selector">
<td><h3 id="CollectorListStoredSnapshotsRequest.process_selector" class="add-link hide-from-toc">2</h3></td>
            <td><code>process_selector</code></td>
            <td>
                <code><a class='link' href='#ProcessSelector'>ProcessSelector</a></code>
            </td>
            <td><p>If present, only retrieve snapshots that refer to matching processes.</p>
</td>
        </tr>
</table>

### CollectorTakeLiveSnapshotRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CollectorTakeLiveSnapshotRequest data-text="CollectorTakeLiveSnapshotRequest"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=215)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CollectorTakeLiveSnapshotRequest.process_selector">
<td><h3 id="CollectorTakeLiveSnapshotRequest.process_selector" class="add-link hide-from-toc">1</h3></td>
            <td><code>process_selector</code></td>
            <td>
                <code><a class='link' href='#ProcessSelector'>ProcessSelector</a></code>
            </td>
            <td><p>The instrumented process(es) to operate on.</p>
<p>If not set, any process will be considered a match.</p>
</td>
        </tr>
        <tr id="CollectorTakeLiveSnapshotRequest.receiver">
<td><h3 id="CollectorTakeLiveSnapshotRequest.receiver" class="add-link hide-from-toc">2</h3></td>
            <td><code>receiver</code></td>
            <td>
                <code>client_end:<a class='link' href='#SnapshotReceiver'>SnapshotReceiver</a></code>
            </td>
            <td><p>Where the elements of the requested snapshot will be sent to.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="CollectorTakeLiveSnapshotRequest.with_contents">
<td><h3 id="CollectorTakeLiveSnapshotRequest.with_contents" class="add-link hide-from-toc">3</h3></td>
            <td><code>with_contents</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the snapshot should include the contents of each memory block.</p>
<p>If not set, false is assumed.</p>
</td>
        </tr>
        <tr id="CollectorTakeLiveSnapshotRequest.multi_process">
<td><h3 id="CollectorTakeLiveSnapshotRequest.multi_process" class="add-link hide-from-toc">4</h3></td>
            <td><code>multi_process</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether this call is allowed to take a snapshot of more than one process
and, therefore, return more than one snapshot.</p>
<p>If not set, false is assumed.</p>
<p>If set to true, each snapshot will be preceded by a SnapshotHeader.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### ExecutableRegion  {#ExecutableRegion data-text="ExecutableRegion"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=116)*
<p>A memory region containing code loaded from an ELF file.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ExecutableRegion.address">
<td><h3 id="ExecutableRegion.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The address of the memory region.</p>
</td>
        </tr>
        <tr id="ExecutableRegion.size">
<td><h3 id="ExecutableRegion.size" class="add-link hide-from-toc">2</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Region size, in bytes.</p>
</td>
        </tr>
        <tr id="ExecutableRegion.file_offset">
<td><h3 id="ExecutableRegion.file_offset" class="add-link hide-from-toc">3</h3></td>
            <td><code>file_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The file offset corresponding to the first byte within the region.</p>
</td>
        </tr>
        <tr id="ExecutableRegion.build_id">
<td><h3 id="ExecutableRegion.build_id" class="add-link hide-from-toc">4</h3></td>
            <td><code>build_id</code></td>
            <td>
                <code><a class='link' href='#BuildId'>BuildId</a></code>
            </td>
            <td><p>The build ID of the ELF file.</p>
</td>
        </tr>
        <tr id="ExecutableRegion.vaddr">
<td><h3 id="ExecutableRegion.vaddr" class="add-link hide-from-toc">5</h3></td>
            <td><code>vaddr</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The address of the memory region relative to the file's load address.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
        <tr id="ExecutableRegion.name">
<td><h3 id="ExecutableRegion.name" class="add-link hide-from-toc">6</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Description of the memory region (e.g. ELF soname or VMO name).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
</table>

### SnapshotHeader  {#SnapshotHeader data-text="SnapshotHeader"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=48)*
<p>Marks the beginning of a new snapshot.</p>
<p>Note: this element is only present in live snapshots taken with
<code>multi_process</code> set to true.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SnapshotHeader.process_name">
<td><h3 id="SnapshotHeader.process_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>process_name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>ZX_PROP_NAME of the process the snapshot is about.</p>
</td>
        </tr>
        <tr id="SnapshotHeader.process_koid">
<td><h3 id="SnapshotHeader.process_koid" class="add-link hide-from-toc">2</h3></td>
            <td><code>process_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>Koid of the process.</p>
</td>
        </tr>
</table>

### StackTrace  {#StackTrace data-text="StackTrace"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=84)*
<p>A stack trace.</p>
<p>In order to avoid exceeding the channel's maximum message size, stack traces can be split in
multiple chunks. Receivers should be prepared to handle multiple StackTrace elements with the
same key and reassemble them by concatenating their program addresses.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StackTrace.stack_trace_key">
<td><h3 id="StackTrace.stack_trace_key" class="add-link hide-from-toc">1</h3></td>
            <td><code>stack_trace_key</code></td>
            <td>
                <code><a class='link' href='#StackTraceKey'>StackTraceKey</a></code>
            </td>
            <td><p>A number that uniquely identifies this stack trace within the parent snapshot.</p>
</td>
        </tr>
        <tr id="StackTrace.program_addresses">
<td><h3 id="StackTrace.program_addresses" class="add-link hide-from-toc">2</h3></td>
            <td><code>program_addresses</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td><p>The program counters corresponding to stack each frame.</p>
<p>Entries are listed in reverse call order: the first entry refers to the leaf frame, and the
last entry refers to the frame at the root of the call stack.</p>
</td>
        </tr>
</table>

### StoredSnapshot  {#StoredSnapshot data-text="StoredSnapshot"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=187)*
<p>A snapshot that is stored on the device and that can be downloaded.</p>
<p>Application-initiated snapshots belong to this category.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StoredSnapshot.snapshot_id">
<td><h3 id="StoredSnapshot.snapshot_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>snapshot_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>A number that uniquely identifies this snapshot within a Collector.</p>
</td>
        </tr>
        <tr id="StoredSnapshot.snapshot_name">
<td><h3 id="StoredSnapshot.snapshot_name" class="add-link hide-from-toc">2</h3></td>
            <td><code>snapshot_name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>The name given to this snapshot.</p>
</td>
        </tr>
        <tr id="StoredSnapshot.process_koid">
<td><h3 id="StoredSnapshot.process_koid" class="add-link hide-from-toc">3</h3></td>
            <td><code>process_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>The koid of the process that this snapshot refers to.</p>
</td>
        </tr>
        <tr id="StoredSnapshot.process_name">
<td><h3 id="StoredSnapshot.process_name" class="add-link hide-from-toc">4</h3></td>
            <td><code>process_name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>The name of the process that this snapshot refers to.</p>
</td>
        </tr>
</table>

### ThreadInfo  {#ThreadInfo data-text="ThreadInfo"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=99)*
<p>Information on a given thread.</p>
<p>Note: Under some circumstances, more than one entry could exist for a given koid (e.g. if the
thread changed its name between different allocations).</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ThreadInfo.thread_info_key">
<td><h3 id="ThreadInfo.thread_info_key" class="add-link hide-from-toc">1</h3></td>
            <td><code>thread_info_key</code></td>
            <td>
                <code><a class='link' href='#ThreadInfoKey'>ThreadInfoKey</a></code>
            </td>
            <td><p>A number that uniquely identifies this entry within the parent snapshot.</p>
</td>
        </tr>
        <tr id="ThreadInfo.koid">
<td><h3 id="ThreadInfo.koid" class="add-link hide-from-toc">2</h3></td>
            <td><code>koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>The koid of the thread that this entry refers to.</p>
</td>
        </tr>
        <tr id="ThreadInfo.name">
<td><h3 id="ThreadInfo.name" class="add-link hide-from-toc">3</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>The name of the thread that this entry refers to.</p>
</td>
        </tr>
</table>


## **UNIONS**

### ProcessSelector [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProcessSelector data-text="ProcessSelector"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=34)*
<p>Filter to restrict an operation to a subset of the available processes.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProcessSelector.by_name">
<td><h3 id="ProcessSelector.by_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>by_name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>Matches any process with the given ZX_PROP_NAME.</p>
</td>
        </tr>
        <tr id="ProcessSelector.by_koid">
<td><h3 id="ProcessSelector.by_koid" class="add-link hide-from-toc">2</h3></td>
            <td><code>by_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>Matches the process with the given koid.
ZX_KOID_KERNEL(1) stands for the kernel.</p>
</td>
        </tr>
</table>

### SnapshotElement [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SnapshotElement data-text="SnapshotElement"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=153)*
<p>An element that is part of a snapshot.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SnapshotElement.allocation">
<td><h3 id="SnapshotElement.allocation" class="add-link hide-from-toc">1</h3></td>
            <td><code>allocation</code></td>
            <td>
                <code><a class='link' href='#Allocation'>Allocation</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SnapshotElement.stack_trace">
<td><h3 id="SnapshotElement.stack_trace" class="add-link hide-from-toc">2</h3></td>
            <td><code>stack_trace</code></td>
            <td>
                <code><a class='link' href='#StackTrace'>StackTrace</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SnapshotElement.executable_region">
<td><h3 id="SnapshotElement.executable_region" class="add-link hide-from-toc">3</h3></td>
            <td><code>executable_region</code></td>
            <td>
                <code><a class='link' href='#ExecutableRegion'>ExecutableRegion</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SnapshotElement.block_contents">
<td><h3 id="SnapshotElement.block_contents" class="add-link hide-from-toc">4</h3></td>
            <td><code>block_contents</code></td>
            <td>
                <code><a class='link' href='#BlockContents'>BlockContents</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SnapshotElement.thread_info">
<td><h3 id="SnapshotElement.thread_info" class="add-link hide-from-toc">5</h3></td>
            <td><code>thread_info</code></td>
            <td>
                <code><a class='link' href='#ThreadInfo'>ThreadInfo</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SnapshotElement.snapshot_header">
<td><h3 id="SnapshotElement.snapshot_header" class="add-link hide-from-toc">6</h3></td>
            <td><code>snapshot_header</code></td>
            <td>
                <code><a class='link' href='#SnapshotHeader'>SnapshotHeader</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### StoredSnapshotIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StoredSnapshotIterator_GetNext_Result data-text="StoredSnapshotIterator_GetNext_Result"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=206)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StoredSnapshotIterator_GetNext_Result.response">
<td><h3 id="StoredSnapshotIterator_GetNext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StoredSnapshotIterator_GetNext_Response'>StoredSnapshotIterator_GetNext_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="StoredSnapshotIterator_GetNext_Result.err">
<td><h3 id="StoredSnapshotIterator_GetNext_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CollectorError'>CollectorError</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_BUILD_ID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=9">MAX_BUILD_ID_LENGTH</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StackTraceKey">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=11">StackTraceKey</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="ThreadInfoKey">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=12">ThreadInfoKey</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
</table>
