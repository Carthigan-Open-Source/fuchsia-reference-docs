[TOC]

# fuchsia.ui.composition


## **PROTOCOLS**

## Allocator {#Allocator}
*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=76)*


### RegisterBufferCollection {#Allocator.RegisterBufferCollection}

<p>A BufferCollection is a set of VMOs created by Sysmem and shared by a number of
participants, one of which is the Flatland Renderer. Some content, such as Images, use a
BufferCollection as their backing memory.</p>
<p>See <a class='link' href='#RegisterBufferCollectionArgs'>RegisterBufferCollectionArgs</a> for information on each argument.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#RegisterBufferCollectionArgs'>RegisterBufferCollectionArgs</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Allocator_RegisterBufferCollection_Result'>Allocator_RegisterBufferCollection_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Allocator_RegisterBufferCollection_Response {#Allocator_RegisterBufferCollection_Response}
*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=83)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BufferCollectionExportToken {#BufferCollectionExportToken}
*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=16)*

<p>A typed wrapper for an eventpair, representing the registry endpoint of a buffer collection.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BufferCollectionExportToken.value">
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BufferCollectionImportToken {#BufferCollectionImportToken}
*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=22)*

<p>A typed wrapper for an eventpair, representing the Image import endpoint of a buffer
collection.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BufferCollectionImportToken.value">
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FramePresentedInfo {#FramePresentedInfo}
*Defined in [fuchsia.ui.composition/prediction_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/prediction_info.fidl;l=55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FramePresentedInfo.actual_presentation_time">
            <td><code>actual_presentation_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The time the frame was presented to the user. This value was captured
after the fact, differentiating it from the <code>presentation_time</code>s
included in <code>FuturePresentationTimes</code>.</p>
</td>
            <td>No default</td>
        </tr><tr id="FramePresentedInfo.presentation_infos">
            <td><code>presentation_infos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PresentReceivedInfo'>PresentReceivedInfo</a>&gt;[32]</code>
            </td>
            <td><p>The presentation informations for each Present2() that comprised the
content of this frame. These are ordered by present submission order.</p>
</td>
            <td>No default</td>
        </tr><tr id="FramePresentedInfo.num_presents_allowed">
            <td><code>num_presents_allowed</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of times remaining that the client can call <code>Present2</code>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### FuturePresentationTimes {#FuturePresentationTimes}
*Defined in [fuchsia.ui.composition/prediction_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/prediction_info.fidl;l=37)*

<p>The data type returned in <code>fuchsia.ui.scenic::RequestPresentationTimes</code>. See
that method description for more information.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FuturePresentationTimes.future_presentations">
            <td><code>future_presentations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PresentationInfo'>PresentationInfo</a>&gt;[8]</code>
            </td>
            <td><p>The future estimated presentation times. They represent the times Scenic
intends to let the client's work be presented over the next few frames.
These values may change after they are queried.</p>
<p>Clients who wish to minimize latency should use these values to schedule
their work accordingly.</p>
</td>
            <td>No default</td>
        </tr><tr id="FuturePresentationTimes.remaining_presents_in_flight_allowed">
            <td><code>remaining_presents_in_flight_allowed</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The amount of Present() calls the client is currently allowed. If the
client calls Present() when this number is zero, the session will be
shut down.</p>
<p>This value is decremented every Present() call, and is incremented every
OnFramePresented() event.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### RegisterBufferCollectionError {#RegisterBufferCollectionError}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=11)*

<p>The set of error codes returned by Allocator::RegisterBufferCollection().</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RegisterBufferCollectionError.BAD_OPERATION">
            <td><code>BAD_OPERATION</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### RegisterBufferCollectionUsage {#RegisterBufferCollectionUsage}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=27)*

<p>The possible usages for registered buffer collection.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RegisterBufferCollectionUsage.DEFAULT">
            <td><code>DEFAULT</code></td>
            <td><code>0</code></td>
            <td><p>DEFAULT means that the specified buffer collection will be used for
Flatland and gfx image creation.</p>
<p>See <a class='link' href='../fuchsia.ui.scenic.internal/'>fuchsia.ui.scenic.internal</a>/<a class='link' href='../fuchsia.ui.scenic.internal/#Flatland.CreateImage'>Flatland.CreateImage</a> for more.</p>
</td>
        </tr><tr id="RegisterBufferCollectionUsage.SCREENSHOT">
            <td><code>SCREENSHOT</code></td>
            <td><code>1</code></td>
            <td><p>SCREENSHOT means that the specified buffer collection will be used for
screenshotting purposes.</p>
</td>
        </tr></table>



## **TABLES**

### PresentReceivedInfo {#PresentReceivedInfo}


*Defined in [fuchsia.ui.composition/prediction_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/prediction_info.fidl;l=26)*

<p>The times we record for each Present2, expressed in nanoseconds in the
<code>CLOCK_MONOTONIC</code> timebase.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="PresentReceivedInfo.present_received_time">
            <td>1</td>
            <td><code>present_received_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The time Scenic receives the Present2 call.</p>
</td>
        </tr><tr id="PresentReceivedInfo.latched_time">
            <td>2</td>
            <td><code>latched_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The time Scenic latched the Present2 call to. This is guaranteed to be
greater than the <code>present_received_time</code>.</p>
</td>
        </tr></table>

### PresentationInfo {#PresentationInfo}


*Defined in [fuchsia.ui.composition/prediction_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/prediction_info.fidl;l=11)*

<p>The times we predict for a future presentation, expressed in nanoseconds in
the <code>CLOCK_MONOTONIC</code> timebase.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="PresentationInfo.latch_point">
            <td>1</td>
            <td><code>latch_point</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The time where Scenic processes all pending updates to its scene graph
and render a new frame. Clients should aim to have all  commands sent
and acquire fences reached in order to have their  content be
presented at the corresponding <code>presentation_time</code>. The <code>latch_point</code>
is guaranteed to be less than <code>presentation_time</code>.</p>
</td>
        </tr><tr id="PresentationInfo.presentation_time">
            <td>2</td>
            <td><code>presentation_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The time in which the enqueued operations submitted before <code>latch_point</code>
take visible effect. This time is usually but not necessarily vsync.</p>
</td>
        </tr></table>

### RegisterBufferCollectionArgs {#RegisterBufferCollectionArgs}


*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=41)*

<p>The table of arguments for <a class='link' href='#RegisterBufferCollection'>RegisterBufferCollection</a>. Note that some
fields below are REQUIRED.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RegisterBufferCollectionArgs.export_token">
            <td>1</td>
            <td><code>export_token</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionExportToken'>BufferCollectionExportToken</a></code>
            </td>
            <td><p>Clients can send <a class='link' href='#export_token'>export_token</a> to register buffer collections with Allocator to be used
later in <a class='link' href='../fuchsia.ui.scenic.internal/'>fuchsia.ui.scenic.internal</a>/<a class='link' href='../fuchsia.ui.scenic.internal/#Flatland'>Flatland</a> instances or other Scenic APIs, such as
Screenshot.</p>
<p>For example, by passing a <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a> containing the matching peer of
<a class='link' href='#BufferCollectionExportToken'>BufferCollectionExportToken</a>, they can create image resources via
<a class='link' href='../fuchsia.ui.scenic.internal/'>fuchsia.ui.scenic.internal</a>/<a class='link' href='../fuchsia.ui.scenic.internal/#Flatland.CreateImage'>Flatland.CreateImage</a>.</p>
<p>Clients should wait for the response before using <code>import_token</code>.</p>
<p>This field is REQUIRED.</p>
</td>
        </tr><tr id="RegisterBufferCollectionArgs.buffer_collection_token">
            <td>2</td>
            <td><code>buffer_collection_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
            <td><p>Flatland participates in the allocation of buffers by setting constraints on the
BufferCollection referenced by <code>buffer_collection_token</code>. It will not block on buffers
being allocated until the client creates content using the BufferCollection.</p>
<p>The buffer collection registered with <code>export_token</code> is available and kept alive as long
as the client holds a valid <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a>. They will be garbage collected
when all <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a>s are closed and all the associated Image resources
are released.</p>
<p>This field is REQUIRED.</p>
</td>
        </tr><tr id="RegisterBufferCollectionArgs.usage">
            <td>3</td>
            <td><code>usage</code></td>
            <td>
                <code><a class='link' href='#RegisterBufferCollectionUsage'>RegisterBufferCollectionUsage</a></code>
            </td>
            <td><p>The client can register a buffer collection for various uses, each
coming with their own unique constraints.</p>
<p>This field is OPTIONAL. If <code>usage</code> is omitted it will be treated as if
it has the DEFAULT option.</p>
</td>
        </tr></table>



## **UNIONS**

### Allocator_RegisterBufferCollection_Result {#Allocator_RegisterBufferCollection_Result}
*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=83)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Allocator_RegisterBufferCollection_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Allocator_RegisterBufferCollection_Response'>Allocator_RegisterBufferCollection_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Allocator_RegisterBufferCollection_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RegisterBufferCollectionError'>RegisterBufferCollectionError</a></code>
            </td>
            <td></td>
        </tr></table>







