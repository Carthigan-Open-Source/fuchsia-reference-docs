<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.endpoint

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Endpoint {#Endpoint}
*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=161)*
<p>Endpoint Interface.
Pre-registered VMOs associated with the Endpoint are tied to the lifetime of the Endpoint. When
the Endpoint is closed, all outstanding registered VMOs are unregistered, references to their
handles dropped and any necessary actions for DisableEndpoint will be called.</p>


### CancelAll {#Endpoint.CancelAll}

<p>Cancels all requests. Returns</p>
<ul>
<li>ZX_ERR_IO_NOT_PRESENT: If device is not running, disconnected, or inactive.</li>
<li>ZX_ERR_IO: If cancel failed due to an unsuccessful request.</li>
</ul>



#### Request {#Endpoint.CancelAll_Request}

&lt;EMPTY&gt;


#### Response {#Endpoint.CancelAll_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Endpoint_CancelAll_Result'>Endpoint_CancelAll_Result</a></code>
            </td>
        </tr>
</table>

### GetAlignmentInfo {#Endpoint.GetAlignmentInfo}

<p>Gets DMA alignment and boundary constraints for client-supplied VMOs.
Callers supplying existing VMOs via <code>VmoInfo.vmo</code> in <code>RegisterVmos()</code> should query
<code>GetAlignmentInfo()</code> to ensure their buffers satisfy controller DMA constraints.</p>



#### Request {#Endpoint.GetAlignmentInfo_Request}

&lt;EMPTY&gt;


#### Response {#Endpoint.GetAlignmentInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Endpoint_GetAlignmentInfo_Result'>Endpoint_GetAlignmentInfo_Result</a></code>
            </td>
        </tr>
</table>

### GetInfo {#Endpoint.GetInfo}

<p>Gets endpoint information</p>



#### Request {#Endpoint.GetInfo_Request}

&lt;EMPTY&gt;


#### Response {#Endpoint.GetInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Endpoint_GetInfo_Result'>Endpoint_GetInfo_Result</a></code>
            </td>
        </tr>
</table>

### OnCompletion {#Endpoint.OnCompletion}

<p>Called on a completion to notify the device driver of a completion event.
Note that if more than MAX_COMPLETIONS_PER_EVENT successful requests with
defer_completion == true have been seen, driver may call OnCompletion multiple times
when defer_completion == false is seen (or failure happens) to return all seen requests
to the client.</p>




#### Response {#Endpoint.OnCompletion_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>completion</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Completion'>Completion</a>&gt;:64</code>
            </td>
        </tr>
</table>

### QueueRequests {#Endpoint.QueueRequests}

<p>Submit Requests to queue. Processed starting with the 0th Request. Submitting a vector of
Requests allows for pre-buffering. On endpoints where <code>supports_scatter_gather</code> is false,
each request must consist of a single VMO that resides entirely within a single physically
contiguous range of memory (i.e. cannot span non-contiguous physical pages or multiple
buffer regions).</p>
<p>Clients are responsible for cache management and ensuring cache coherency. The explanation
to follow concerns VMOs that have been previously registered via RegisterVmos. The following
rules must be followed:</p>
<ol>
<li>
<p>After writing to VMO-backed buffers, the caller must call zx_cache_flush with
ZX_CACHE_FLUSH_DATA before invoking QueueRequests, causing the hardware to DMA-process
the buffer. This avoids both stale buffer data being DMA-read, and a concurrent race
between the hardware and CPU to update the same addresses.</p>
</li>
<li>
<p>Before reading from VMO-backed buffers, the caller must call zx_cache_flush with
ZX_CACHE_FLUSH_DATA | ZX_CACHE_FLUSH_INVALIDATE after the buffer contents have been
DMA-written by the hardware. This implies a non-dirty cache (see #1 above) and ensures
any subsequent CPU-reads fetch the previously DMA-written data from RAM.</p>
</li>
</ol>
<p>Failing to adhere to these rules will result in the exchange of corrupted and/or stale data.
If the VMO is not virtually mapped (uncommon), zx_vmo_op_range should be used in lieu of
zx_cache_flush. If the usb::FidlRequest types are in use, they contain helpers for these
operations.</p>
<p>Requests may be pre-buffered. In other words, requests may be queued for data that is not
present/ready in the buffer yet. The USB Endpoint Server consuming requests does not care
if the data in the buffer is ready or not and will always process requests on schedule. It
is the responsibility of the USB Endpoint Client that submits requests to ensure that data
is ready on schedule (taking into consideration cache management above).</p>
<ul>
<li>Definition of "on schedule" varies for different endpoints and controllers. In general,
this will be communicated by the <code>lead_time</code> parameter returned by <code>GetInfo</code>.</li>
</ul>



#### Request {#Endpoint.QueueRequests_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>req</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.usb.request/'>fuchsia.hardware.usb.request</a>/<a class='link' href='../fuchsia.hardware.usb.request/#Request'>Request</a>&gt;:64</code>
            </td>
        </tr>
</table>


### RegisterVmos {#Endpoint.RegisterVmos}

<p>Registers and pins VMOs to the <code>vmo_ids</code>. Returns</p>
<ul>
<li><code>vmos</code>: Handles to successfully registered <code>vmo_ids</code> (populated for both server-allocated
and client-supplied VMOs).
Entries fail registration and are omitted from <code>vmos</code> if <code>id</code> is missing or already
registered, if both or neither of <code>size</code> and <code>vmo</code> are provided, if <code>size</code> (or the supplied
VMO's size) is zero, if a supplied <code>vmo</code> lacks required rights or is resizable or
pager-backed, or if pinning/mapping the VMO fails.</li>
</ul>



#### Request {#Endpoint.RegisterVmos_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>vmo_ids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#VmoInfo'>VmoInfo</a>&gt;:64</code>
            </td>
        </tr>
</table>


#### Response {#Endpoint.RegisterVmos_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>vmos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#VmoHandle'>VmoHandle</a>&gt;:64</code>
            </td>
        </tr>
</table>

### UnregisterVmos {#Endpoint.UnregisterVmos}

<p>Unregisters the VMOs corresponding to the vmo_ids. Returns</p>
<ul>
<li>failed_vmo_ids: vmo_ids that failed to unregister.</li>
<li>errors: Error values that correspond 1:1 to failed_vmo_ids above.</li>
</ul>



#### Request {#Endpoint.UnregisterVmos_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>vmo_ids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.usb.request/'>fuchsia.hardware.usb.request</a>/<a class='link' href='../fuchsia.hardware.usb.request/#VmoId'>VmoId</a>&gt;:64</code>
            </td>
        </tr>
</table>


#### Response {#Endpoint.UnregisterVmos_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>failed_vmo_ids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.usb.request/'>fuchsia.hardware.usb.request</a>/<a class='link' href='../fuchsia.hardware.usb.request/#VmoId'>VmoId</a>&gt;:64</code>
            </td>
        </tr>
        <tr>
            <td><code>errors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a>&gt;:64</code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Endpoint_CancelAll_Response  {#Endpoint_CancelAll_Response data-text="Endpoint_CancelAll_Response"}
*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=243)*

&lt;EMPTY&gt;

### Endpoint_GetAlignmentInfo_Response  {#Endpoint_GetAlignmentInfo_Response data-text="Endpoint_GetAlignmentInfo_Response"}
*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=170)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Endpoint_GetAlignmentInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#AlignmentInfo'>AlignmentInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Endpoint_GetInfo_Response  {#Endpoint_GetInfo_Response data-text="Endpoint_GetInfo_Response"}
*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=163)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Endpoint_GetInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#EndpointInfo'>EndpointInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### AlignmentInfo  {#AlignmentInfo data-text="AlignmentInfo"}


*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=55)*
<p>DMA alignment and boundary constraints for client-supplied VMOs registered via <code>RegisterVmos()</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AlignmentInfo.alignment_log2">
<td><h3 id="AlignmentInfo.alignment_log2" class="add-link hide-from-toc">1</h3></td>
            <td><code>alignment_log2</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Required byte alignment as a base-2 exponent (e.g. 13 for an 8KiB alignment). If given,
will be nonzero. If not given, no alignment constraints exist.</p>
</td>
        </tr>
        <tr id="AlignmentInfo.boundary">
<td><h3 id="AlignmentInfo.boundary" class="add-link hide-from-toc">2</h3></td>
            <td><code>boundary</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Physical address boundary (in bytes) that a single DMA transfer segment must not cross. If
given, will be a nonzero power of two (e.g. 65536 for a 64KiB boundary). If not given, no
boundary constraints exist.</p>
</td>
        </tr>
</table>

### BulkEndpointInfo  {#BulkEndpointInfo data-text="BulkEndpointInfo"}


*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=11)*
<p>Bulk Endpoint Information</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BulkEndpointInfo.supports_scatter_gather">
<td><h3 id="BulkEndpointInfo.supports_scatter_gather" class="add-link hide-from-toc">1</h3></td>
            <td><code>supports_scatter_gather</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the endpoint controller supports multi-page / multi-TRB scatter-gather chaining.
If false, each request must consist of a single VMO that resides entirely within a single
physically contiguous range of memory (i.e. cannot span non-contiguous physical pages or
multiple buffer regions).</p>
</td>
        </tr>
</table>

### Completion [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Completion data-text="Completion"}


*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=125)*
<p>Completion</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Completion.request">
<td><h3 id="Completion.request" class="add-link hide-from-toc">1</h3></td>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.request/'>fuchsia.hardware.usb.request</a>/<a class='link' href='../fuchsia.hardware.usb.request/#Request'>Request</a></code>
            </td>
            <td><p>Request completed.</p>
</td>
        </tr>
        <tr id="Completion.status">
<td><h3 id="Completion.status" class="add-link hide-from-toc">2</h3></td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
            <td><p>Completion status. Common return status codes include:</p>
<ul>
<li><code>ZX_OK</code>: Success.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The requested operation or feature is unsupported (e.g. the
request requires scatter-gather on an endpoint where <code>supports_scatter_gather</code> is
false, such as spanning non-contiguous physical pages or multiple buffer regions).</li>
<li><code>ZX_ERR_IO_NOT_PRESENT</code>: The device is no longer present (e.g. physically
disconnected or powered off). When received, callers should terminate
transfer loops without re-queuing.</li>
<li><code>ZX_ERR_INVALID_ARGS</code>: Invalid request parameters.</li>
<li><code>ZX_ERR_BAD_STATE</code>: Driver is in an invalid state.</li>
<li><code>ZX_ERR_IO_REFUSED</code>: The device or controller refused or halted the
transfer (e.g. the endpoint was halted/stalled by host
<code>SET_FEATURE(ENDPOINT_HALT)</code> or hardware transfer abort). Buffers may be
re-queued/recycled once the halt condition is cleared.</li>
<li><code>ZX_ERR_CANCELED</code>: The transfer was explicitly canceled by client software
(e.g. via <code>CancelAll</code>).</li>
<li><code>ZX_ERR_NO_MEMORY</code>: Memory allocation failed.</li>
<li><code>ZX_ERR_INTERNAL</code>: Internal driver error.</li>
<li><code>ZX_ERR_IO_MISSED_DEADLINE</code>: The transfer missed its deadline.</li>
<li><code>ZX_ERR_IO</code>: General I/O error.</li>
<li><code>ZX_ERR_IO_INVALID</code>: Invalid I/O operation.</li>
</ul>
</td>
        </tr>
        <tr id="Completion.transfer_size">
<td><h3 id="Completion.transfer_size" class="add-link hide-from-toc">3</h3></td>
            <td><code>transfer_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Bytes successfully transferred.</p>
</td>
        </tr>
        <tr id="Completion.wake_lease">
<td><h3 id="Completion.wake_lease" class="add-link hide-from-toc">4</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>Wake lease if this completion took the system out of suspend.</p>
</td>
        </tr>
</table>

### ControlEndpointInfo  {#ControlEndpointInfo data-text="ControlEndpointInfo"}


*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=20)*
<p>Control Endpoint Information</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### InterruptEndpointInfo  {#InterruptEndpointInfo data-text="InterruptEndpointInfo"}


*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=34)*
<p>Interrupt Endpoint Information</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InterruptEndpointInfo.supports_scatter_gather">
<td><h3 id="InterruptEndpointInfo.supports_scatter_gather" class="add-link hide-from-toc">1</h3></td>
            <td><code>supports_scatter_gather</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the endpoint controller supports multi-page / multi-TRB scatter-gather chaining.
If false, each request must consist of a single VMO that resides entirely within a single
physically contiguous range of memory (i.e. cannot span non-contiguous physical pages or
multiple buffer regions).</p>
</td>
        </tr>
</table>

### IsochronousEndpointInfo  {#IsochronousEndpointInfo data-text="IsochronousEndpointInfo"}


*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=23)*
<p>Isochronous Endpoint Information</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="IsochronousEndpointInfo.lead_time">
<td><h3 id="IsochronousEndpointInfo.lead_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>lead_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Lead time described in number of transfers.</p>
</td>
        </tr>
        <tr id="IsochronousEndpointInfo.supports_scatter_gather">
<td><h3 id="IsochronousEndpointInfo.supports_scatter_gather" class="add-link hide-from-toc">2</h3></td>
            <td><code>supports_scatter_gather</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the endpoint controller supports multi-page / multi-TRB scatter-gather chaining.
If false, each request must consist of a single VMO that resides entirely within a single
physically contiguous range of memory (i.e. cannot span non-contiguous physical pages or
multiple buffer regions).</p>
</td>
        </tr>
</table>

### VmoHandle [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#VmoHandle data-text="VmoHandle"}


*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=117)*
<p>VMO handle returned for registered VMOs. Only used as a return value for <code>RegisterVmos()</code> to
associate a VMO handle with the VmoId it was registered to.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VmoHandle.id">
<td><h3 id="VmoHandle.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.request/'>fuchsia.hardware.usb.request</a>/<a class='link' href='../fuchsia.hardware.usb.request/#VmoId'>VmoId</a></code>
            </td>
            <td><p>ID corresponding to the registered VMO as passed in by <code>RegisterVmos()</code> through <code>VmoInfo</code>.</p>
</td>
        </tr>
        <tr id="VmoHandle.vmo">
<td><h3 id="VmoHandle.vmo" class="add-link hide-from-toc">2</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Handle to VMO.</p>
</td>
        </tr>
</table>

### VmoInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#VmoInfo data-text="VmoInfo"}


*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=82)*
<p>VMO information for registering VMOs. Only used for <code>RegisterVmos()</code> to convey the ID to
register a VMO to, and either the size of a new VMO to allocate or an existing client-supplied
VMO handle (<code>size</code> and <code>vmo</code> are mutually exclusive).</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VmoInfo.id">
<td><h3 id="VmoInfo.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.request/'>fuchsia.hardware.usb.request</a>/<a class='link' href='../fuchsia.hardware.usb.request/#VmoId'>VmoId</a></code>
            </td>
            <td><p>ID corresponding to the VMO to be registered. Required.</p>
</td>
        </tr>
        <tr id="VmoInfo.size">
<td><h3 id="VmoInfo.size" class="add-link hide-from-toc">2</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size (in bytes) of a new VMO for the endpoint server to allocate and pin under <code>id</code>.
Must be non-zero, and must be omitted when <code>vmo</code> is provided.</p>
<p>Server-allocated VMOs are returned with no dirty CPU cache lines from allocation before
the first DMA transfer (requiring a server flush only on systems with non-coherent DMA).</p>
</td>
        </tr>
        <tr id="VmoInfo.vmo">
<td><h3 id="VmoInfo.vmo" class="add-link hide-from-toc">3</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Client-supplied VMO handle to register and pin across its full kernel size (<code>zx_vmo_get_size</code>,
which must be non-zero) under <code>id</code>. Must be omitted when <code>size</code> is provided.</p>
<p>Supplying an existing VMO handle allows multiple endpoints (or external buffer
producers/consumers) to share the same underlying physical memory for zero-copy transfers.
Client-supplied VMOs must satisfy the following requirements:</p>
<ul>
<li><strong>Rights</strong>: The handle must carry <code>ZX_RIGHT_TRANSFER</code>, <code>ZX_RIGHT_DUPLICATE</code>,
<code>ZX_RIGHT_MAP</code>, <code>ZX_RIGHT_READ</code>, and <code>ZX_RIGHT_WRITE</code>.</li>
<li><strong>Backing properties</strong>: The VMO must be non-resizable and non-pager-backed (servers pin
and map VMOs synchronously while holding internal endpoint locks).</li>
<li><strong>DMA alignment and contiguity</strong>: Buffers must satisfy the controller constraints
reported by <code>GetAlignmentInfo()</code>, and must be physically contiguous
(<code>zx_vmo_create_contiguous</code>) on endpoints where <code>supports_scatter_gather</code> (from
<code>GetInfo()</code>) is <code>false</code>.</li>
<li><strong>Cache coherency</strong>: In addition to the per-request rules on <code>QueueRequests()</code>, callers
must perform an initial cache clean-and-invalidate (<code>ZX_VMO_OP_CACHE_CLEAN_INVALIDATE</code> or
<code>ZX_CACHE_FLUSH_DATA | ZX_CACHE_FLUSH_INVALIDATE</code>) before the first DMA transfer if the
VMO was newly allocated or ever touched by the CPU (including initial page zeroing), and
must align sub-region offsets and sizes to the CPU data cache-line size
(<code>zx_system_get_dcache_line_size()</code>) if sharing distinct sub-regions of the VMO
concurrently with CPU buffers.</li>
</ul>
</td>
        </tr>
</table>


## **UNIONS**

### EndpointInfo [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#EndpointInfo data-text="EndpointInfo"}
*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=43)*
<p>Endpoint Information</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="EndpointInfo.bulk">
<td><h3 id="EndpointInfo.bulk" class="add-link hide-from-toc">1</h3></td>
            <td><code>bulk</code></td>
            <td>
                <code><a class='link' href='#BulkEndpointInfo'>BulkEndpointInfo</a></code>
            </td>
            <td><p>Bulk endpoint information</p>
</td>
        </tr>
        <tr id="EndpointInfo.control">
<td><h3 id="EndpointInfo.control" class="add-link hide-from-toc">2</h3></td>
            <td><code>control</code></td>
            <td>
                <code><a class='link' href='#ControlEndpointInfo'>ControlEndpointInfo</a></code>
            </td>
            <td><p>Control endpoint information</p>
</td>
        </tr>
        <tr id="EndpointInfo.isochronous">
<td><h3 id="EndpointInfo.isochronous" class="add-link hide-from-toc">3</h3></td>
            <td><code>isochronous</code></td>
            <td>
                <code><a class='link' href='#IsochronousEndpointInfo'>IsochronousEndpointInfo</a></code>
            </td>
            <td><p>Isochronous endpoint information</p>
</td>
        </tr>
        <tr id="EndpointInfo.interrupt">
<td><h3 id="EndpointInfo.interrupt" class="add-link hide-from-toc">4</h3></td>
            <td><code>interrupt</code></td>
            <td>
                <code><a class='link' href='#InterruptEndpointInfo'>InterruptEndpointInfo</a></code>
            </td>
            <td><p>Interrupt endpoint information</p>
</td>
        </tr>
</table>

### Endpoint_CancelAll_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Endpoint_CancelAll_Result data-text="Endpoint_CancelAll_Result"}
*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=243)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Endpoint_CancelAll_Result.response">
<td><h3 id="Endpoint_CancelAll_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Endpoint_CancelAll_Response'>Endpoint_CancelAll_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Endpoint_CancelAll_Result.err">
<td><h3 id="Endpoint_CancelAll_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Endpoint_GetAlignmentInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Endpoint_GetAlignmentInfo_Result data-text="Endpoint_GetAlignmentInfo_Result"}
*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=170)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Endpoint_GetAlignmentInfo_Result.response">
<td><h3 id="Endpoint_GetAlignmentInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Endpoint_GetAlignmentInfo_Response'>Endpoint_GetAlignmentInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Endpoint_GetAlignmentInfo_Result.err">
<td><h3 id="Endpoint_GetAlignmentInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Endpoint_GetInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Endpoint_GetInfo_Result data-text="Endpoint_GetInfo_Result"}
*Defined in [fuchsia.hardware.usb.endpoint/endpoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=163)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Endpoint_GetInfo_Result.response">
<td><h3 id="Endpoint_GetInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Endpoint_GetInfo_Response'>Endpoint_GetInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Endpoint_GetInfo_Result.err">
<td><h3 id="Endpoint_GetInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_COMPLETIONS_PER_EVENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=77">MAX_COMPLETIONS_PER_EVENT</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Limit on the number of completions delivered in a single <code>OnCompletion</code> event to avoid
exceeding the Zircon channel message size limit (<code>ZX_CHANNEL_MAX_MSG_BYTES</code> = 64KB) even with
scatter-gather buffer chaining.</p>
</td>
        </tr>
        <tr id="REQUEST_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=72">REQUEST_MAX</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Limit on the number of Requests in one call to <code>QueueRequests()</code>.</p>
</td>
        </tr>
        <tr id="VMO_VECTOR_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.endpoint/endpoint.fidl;l=69">VMO_VECTOR_MAX</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Limit on the number of VMOs in one call to <code>RegisterVmos()</code> or <code>UnregisterVmos()</code>.
Bounded by the Zircon channel handle limit (<code>ZX_CHANNEL_MAX_MSG_HANDLES</code> = 64) since
<code>RegisterVmos()</code> transfers vectors of VMO handles in both its request (when client-supplied
VMOs are passed) and response.</p>
</td>
        </tr>
</table>
