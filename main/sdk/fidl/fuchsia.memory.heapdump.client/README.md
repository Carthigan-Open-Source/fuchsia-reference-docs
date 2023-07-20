<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.memory.heapdump.client

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>


## **PROTOCOLS**

## Collector {#Collector}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=174)*
<p>Protocol to request and retrieve memory profiles.</p>


### DownloadStoredSnapshot {#Collector.DownloadStoredSnapshot}

<p>Retrieves a stored snapshot.</p>



#### Request {#Collector.DownloadStoredSnapshot_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>snapshot_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Collector.DownloadStoredSnapshot_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Collector_DownloadStoredSnapshot_Result'>Collector_DownloadStoredSnapshot_Result</a></code>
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


#### Response {#Collector.ListStoredSnapshots_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Collector_ListStoredSnapshots_Result'>Collector_ListStoredSnapshots_Result</a></code>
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


#### Response {#Collector.TakeLiveSnapshot_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Collector_TakeLiveSnapshot_Result'>Collector_TakeLiveSnapshot_Result</a></code>
            </td>
        </tr>
</table>

## SnapshotReceiver {#SnapshotReceiver}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=135)*
<p>Protocol to transmit a snapshot as a stream of elements.</p>


### Batch {#SnapshotReceiver.Batch}

<p>Delivers a batch of snapshot elements.</p>
<p>It will be called repeatedly until no elements are left, and then one final time with an
empty vector to signal the end of the stream.</p>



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

## StoredSnapshotIterator {#StoredSnapshotIterator}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=163)*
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
            <td><code>batch</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StoredSnapshot'>StoredSnapshot</a>&gt;</code>
            </td>
        </tr>
</table>


## **STRUCTS**

### BuildId  {#BuildId data-text="BuildId"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=92)*
<p>An ELF build ID.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BuildId.value">
            <td><code>value</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Collector_DownloadStoredSnapshot_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Collector_DownloadStoredSnapshot_Response data-text="Collector_DownloadStoredSnapshot_Response"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=207)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Collector_DownloadStoredSnapshot_Response.receiver">
            <td><code>receiver</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#SnapshotReceiver'>SnapshotReceiver</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Collector_ListStoredSnapshots_Response  {#Collector_ListStoredSnapshots_Response data-text="Collector_ListStoredSnapshots_Response"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=199)*

&lt;EMPTY&gt;

### Collector_TakeLiveSnapshot_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Collector_TakeLiveSnapshot_Response data-text="Collector_TakeLiveSnapshot_Response"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=186)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Collector_TakeLiveSnapshot_Response.receiver">
            <td><code>receiver</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#SnapshotReceiver'>SnapshotReceiver</a>&gt;</code>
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


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=43)*
<p>An allocated memory block.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Allocation.address">
<td><h3 id="Allocation.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The address of the memory block.</p>
</td>
        </tr>
        <tr id="Allocation.size">
<td><h3 id="Allocation.size" class="add-link hide-from-toc">2</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Block size, in bytes.</p>
</td>
        </tr>
        <tr id="Allocation.stack_trace_key">
<td><h3 id="Allocation.stack_trace_key" class="add-link hide-from-toc">3</h3></td>
            <td><code>stack_trace_key</code></td>
            <td>
                <code><a class='link' href='#StackTraceKey'>StackTraceKey</a></code>
            </td>
            <td><p>The stack trace of the allocation site.</p>
</td>
        </tr>
        <tr id="Allocation.timestamp">
<td><h3 id="Allocation.timestamp" class="add-link hide-from-toc">4</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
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
            <td><p>The allocating thread.</p>
</td>
        </tr>
</table>

### BlockContents  {#BlockContents data-text="BlockContents"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=117)*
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

### CollectorListStoredSnapshotsRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CollectorListStoredSnapshotsRequest data-text="CollectorListStoredSnapshotsRequest"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=191)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CollectorListStoredSnapshotsRequest.iterator">
<td><h3 id="CollectorListStoredSnapshotsRequest.iterator" class="add-link hide-from-toc">1</h3></td>
            <td><code>iterator</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#StoredSnapshotIterator'>StoredSnapshotIterator</a>&gt;</code>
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

### CollectorTakeLiveSnapshotRequest  {#CollectorTakeLiveSnapshotRequest data-text="CollectorTakeLiveSnapshotRequest"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=176)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CollectorTakeLiveSnapshotRequest.process_selector">
<td><h3 id="CollectorTakeLiveSnapshotRequest.process_selector" class="add-link hide-from-toc">1</h3></td>
            <td><code>process_selector</code></td>
            <td>
                <code><a class='link' href='#ProcessSelector'>ProcessSelector</a></code>
            </td>
            <td><p>The instrumented process to operate on.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="CollectorTakeLiveSnapshotRequest.with_contents">
<td><h3 id="CollectorTakeLiveSnapshotRequest.with_contents" class="add-link hide-from-toc">2</h3></td>
            <td><code>with_contents</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the snapshot should include the contents of each memory block.</p>
<p>If not set, false is assumed.</p>
</td>
        </tr>
</table>

### ExecutableRegion  {#ExecutableRegion data-text="ExecutableRegion"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=97)*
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
</table>

### StackTrace  {#StackTrace data-text="StackTrace"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=65)*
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


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=148)*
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
                <code>string[32]</code>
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
                <code>string[32]</code>
            </td>
            <td><p>The name of the process that this snapshot refers to.</p>
</td>
        </tr>
</table>

### ThreadInfo  {#ThreadInfo data-text="ThreadInfo"}


*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=80)*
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
                <code>string[32]</code>
            </td>
            <td><p>The name of the thread that this entry refers to.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Collector_DownloadStoredSnapshot_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Collector_DownloadStoredSnapshot_Result data-text="Collector_DownloadStoredSnapshot_Result"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=207)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Collector_DownloadStoredSnapshot_Result.response">
<td><h3 id="Collector_DownloadStoredSnapshot_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Collector_DownloadStoredSnapshot_Response'>Collector_DownloadStoredSnapshot_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Collector_DownloadStoredSnapshot_Result.err">
<td><h3 id="Collector_DownloadStoredSnapshot_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CollectorError'>CollectorError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Collector_ListStoredSnapshots_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Collector_ListStoredSnapshots_Result data-text="Collector_ListStoredSnapshots_Result"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=199)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Collector_ListStoredSnapshots_Result.response">
<td><h3 id="Collector_ListStoredSnapshots_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Collector_ListStoredSnapshots_Response'>Collector_ListStoredSnapshots_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Collector_ListStoredSnapshots_Result.err">
<td><h3 id="Collector_ListStoredSnapshots_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CollectorError'>CollectorError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Collector_TakeLiveSnapshot_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Collector_TakeLiveSnapshot_Result data-text="Collector_TakeLiveSnapshot_Result"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=186)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Collector_TakeLiveSnapshot_Result.response">
<td><h3 id="Collector_TakeLiveSnapshot_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Collector_TakeLiveSnapshot_Response'>Collector_TakeLiveSnapshot_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Collector_TakeLiveSnapshot_Result.err">
<td><h3 id="Collector_TakeLiveSnapshot_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CollectorError'>CollectorError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ProcessSelector [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProcessSelector data-text="ProcessSelector"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=34)*
<p>Filter to restrict an operation to a subset of the available processes.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProcessSelector.by_name">
<td><h3 id="ProcessSelector.by_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>by_name</code></td>
            <td>
                <code>string[32]</code>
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
            <td><p>Matches the process with the given koid.</p>
</td>
        </tr>
</table>

### SnapshotElement [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SnapshotElement data-text="SnapshotElement"}
*Defined in [fuchsia.memory.heapdump.client/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.heapdump.client/client.fidl;l=126)*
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
