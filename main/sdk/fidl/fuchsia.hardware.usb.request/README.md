<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.request

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>





## **TABLES**

### BufferRegion [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferRegion data-text="BufferRegion"}


*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=34)*
<p>Buffer region containing data.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferRegion.buffer">
<td><h3 id="BufferRegion.buffer" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='#Buffer'>Buffer</a></code>
            </td>
            <td><p>Buffer for data</p>
</td>
        </tr>
        <tr id="BufferRegion.offset">
<td><h3 id="BufferRegion.offset" class="add-link hide-from-toc">2</h3></td>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset into the VMO to start reading or writing. This is relative to the offset passed to
RegisterVmos if using vmo_id.</p>
</td>
        </tr>
        <tr id="BufferRegion.size">
<td><h3 id="BufferRegion.size" class="add-link hide-from-toc">3</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes to read/write from/to this buffer region.</p>
</td>
        </tr>
</table>

### BulkRequestInfo  {#BulkRequestInfo data-text="BulkRequestInfo"}


*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=51)*
<p>Bulk Request Information</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### ControlRequestInfo  {#ControlRequestInfo data-text="ControlRequestInfo"}


*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=45)*
<p>Control Request Information</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControlRequestInfo.setup">
<td><h3 id="ControlRequestInfo.setup" class="add-link hide-from-toc">1</h3></td>
            <td><code>setup</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSetup'>UsbSetup</a></code>
            </td>
            <td><p>Control Transfer required Setup packet</p>
</td>
        </tr>
</table>

### InterruptRequestInfo  {#InterruptRequestInfo data-text="InterruptRequestInfo"}


*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=60)*
<p>Interrupt Request Information</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### IsochronousRequestInfo  {#IsochronousRequestInfo data-text="IsochronousRequestInfo"}


*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=54)*
<p>Isochronous Request Information.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="IsochronousRequestInfo.frame_id">
<td><h3 id="IsochronousRequestInfo.frame_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>frame_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Frame ID</p>
</td>
        </tr>
</table>

### Request [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Request data-text="Request"}


*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=76)*
<p>Requests passed over fuchsia.hardware.usb.endpoint.Endpoint.
See fuchsia.hardware.usb.endpoint.Endpoint::QueueRequests for more details.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Request.data">
<td><h3 id="Request.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BufferRegion'>BufferRegion</a>&gt;</code>
            </td>
            <td><p>Data. This array is consumed in-order, and allows for scatter/gather semantics across
physically non-contiguous regions of a large buffer.</p>
</td>
        </tr>
        <tr id="Request.defer_completion">
<td><h3 id="Request.defer_completion" class="add-link hide-from-toc">2</h3></td>
            <td><code>defer_completion</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates not to complete this Request when done unless it failed.
All Requests up to the next defer_completion == false are responded to as one unit.</p>
</td>
        </tr>
        <tr id="Request.information">
<td><h3 id="Request.information" class="add-link hide-from-toc">3</h3></td>
            <td><code>information</code></td>
            <td>
                <code><a class='link' href='#RequestInfo'>RequestInfo</a></code>
            </td>
            <td><p>Extra information needed for Request.</p>
</td>
        </tr>
        <tr id="Request.short">
<td><h3 id="Request.short" class="add-link hide-from-toc">4</h3></td>
            <td><code>short</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if this is a short transfer sending less than what the receiver is
expecting. Controllers ensure this transfer is terminated by a short
packet.</p>
<p>Interpreted as false if absent.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Buffer [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Buffer data-text="Buffer"}
*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=26)*
<p>Data buffer. There are two supported ways data may be conveyed, corresponding to the two
members of the Buffer union:</p>
<ol>
<li>vmo_id: Pre-registered VMO. A driver may preregister VMOs using the
fuchsia.hardware.usb.endpoint.Endpoint::RegisterVmos method. These VMOs are saved by
the underlying USB driver in correspondence to the given vmo_id. Future Requests may
refer to this by the unique vmo_id.
Because VMOs are reused across Requests and saved by the underlying driver, each VMO
only needs to be pinned/unpinned once.</li>
<li>data: A data buffer for data that is not associated with a VMO. The underlying USB driver
should allocate its own VMO, copy the data from the buffer, and pin the VMO. This
should not be used often and not for large amounts of data.</li>
</ol>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Buffer.vmo_id">
<td><h3 id="Buffer.vmo_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmo_id</code></td>
            <td>
                <code><a class='link' href='#VmoId'>VmoId</a></code>
            </td>
            <td><p>The ID of a VMO that was previously registered.</p>
</td>
        </tr>
        <tr id="Buffer.data">
<td><h3 id="Buffer.data" class="add-link hide-from-toc">2</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:1024</code>
            </td>
            <td><p>Embedded data buffer to copy data to/from.</p>
</td>
        </tr>
</table>

### RequestInfo [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RequestInfo data-text="RequestInfo"}
*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=63)*
<p>Extra information needed for different types of Requests.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RequestInfo.control">
<td><h3 id="RequestInfo.control" class="add-link hide-from-toc">1</h3></td>
            <td><code>control</code></td>
            <td>
                <code><a class='link' href='#ControlRequestInfo'>ControlRequestInfo</a></code>
            </td>
            <td><p>Control Request Information</p>
</td>
        </tr>
        <tr id="RequestInfo.bulk">
<td><h3 id="RequestInfo.bulk" class="add-link hide-from-toc">2</h3></td>
            <td><code>bulk</code></td>
            <td>
                <code><a class='link' href='#BulkRequestInfo'>BulkRequestInfo</a></code>
            </td>
            <td><p>Bulk Request Information</p>
</td>
        </tr>
        <tr id="RequestInfo.isochronous">
<td><h3 id="RequestInfo.isochronous" class="add-link hide-from-toc">3</h3></td>
            <td><code>isochronous</code></td>
            <td>
                <code><a class='link' href='#IsochronousRequestInfo'>IsochronousRequestInfo</a></code>
            </td>
            <td><p>Isochronous Request Information</p>
</td>
        </tr>
        <tr id="RequestInfo.interrupt">
<td><h3 id="RequestInfo.interrupt" class="add-link hide-from-toc">4</h3></td>
            <td><code>interrupt</code></td>
            <td>
                <code><a class='link' href='#InterruptRequestInfo'>InterruptRequestInfo</a></code>
            </td>
            <td><p>Interrupt Request Information</p>
</td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_TRANSFER_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=13">MAX_TRANSFER_SIZE</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Limit on the max transfer size of Requests by embedding data (see Buffer::data).
Set to 1024 to accommodate typical SuperSpeed USB packet payloads.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VmoId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=9">VmoId</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
</table>
