<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.request

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>





## **TABLES**

### BufferRegion  {#BufferRegion data-text="BufferRegion"}


*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=12)*
<p>Buffer region containing data.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferRegion.vmo_id">
<td><h3 id="BufferRegion.vmo_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmo_id</code></td>
            <td>
                <code><a class='link' href='#VmoId'>VmoId</a></code>
            </td>
            <td><p>The ID of a VMO that was previously registered via RegisterVmos.</p>
<p>Required for non-empty regions.</p>
</td>
        </tr>
        <tr id="BufferRegion.offset">
<td><h3 id="BufferRegion.offset" class="add-link hide-from-toc">2</h3></td>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset in bytes from the start of the registered VMO to start reading or writing.</p>
<p>Interpreted as 0 if absent.</p>
</td>
        </tr>
        <tr id="BufferRegion.size">
<td><h3 id="BufferRegion.size" class="add-link hide-from-toc">3</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of bytes to read or write in this buffer region.</p>
</td>
        </tr>
</table>

### BulkRequestInfo  {#BulkRequestInfo data-text="BulkRequestInfo"}


*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=32)*
<p>Bulk Request Information</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### ControlRequestInfo  {#ControlRequestInfo data-text="ControlRequestInfo"}


*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=26)*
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


*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=41)*
<p>Interrupt Request Information</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### IsochronousRequestInfo  {#IsochronousRequestInfo data-text="IsochronousRequestInfo"}


*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=35)*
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

### Request  {#Request data-text="Request"}


*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=57)*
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
<p>Interpreted as false if absent.</p>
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

### RequestInfo [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RequestInfo data-text="RequestInfo"}
*Defined in [fuchsia.hardware.usb.request/request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.request/request.fidl;l=44)*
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
