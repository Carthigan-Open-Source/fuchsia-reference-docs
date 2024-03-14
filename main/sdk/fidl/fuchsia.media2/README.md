<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.media2

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



## **STRUCTS**

### Asap  {#Asap data-text="Asap"}
*Defined in [fuchsia.media2/transport.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media2/transport.fidl;l=10)*
<p>As soon as possible.</p>

&lt;EMPTY&gt;

### PayloadRange  {#PayloadRange data-text="PayloadRange"}
*Defined in [fuchsia.media2/payload_range.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media2/payload_range.fidl;l=8)*
<p>Describes a packet payload.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PayloadRange.buffer_id">
            <td><code>buffer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The id of the buffer in which the payload resides.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PayloadRange.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The offset of the payload in the specified buffer.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PayloadRange.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The size in bytes of the payload.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### ConsumerClosedReason [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConsumerClosedReason data-text="ConsumerClosedReason"}
Type: <code>uint32</code>

*Defined in [fuchsia.media2/reasons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media2/reasons.fidl;l=18)*
<p>Used to indicate why a consumer has closed a stream sink connection.
TODO(dalesat): Expand this enum as needed.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConsumerClosedReason.REQUESTED_BY_CLIENT">
<td><h3 id="ConsumerClosedReason.REQUESTED_BY_CLIENT" class="add-link hide-from-toc">REQUESTED_BY_CLIENT</h3></td>
            <td><code>1</code></td>
            <td><p>The consumer's client requested that the connection be closed.</p>
</td>
        </tr>
        <tr id="ConsumerClosedReason.PROTOCOL_ERROR">
<td><h3 id="ConsumerClosedReason.PROTOCOL_ERROR" class="add-link hide-from-toc">PROTOCOL_ERROR</h3></td>
            <td><code>2</code></td>
            <td><p>The client violated the StreamSink protocol. For example, the client's
StartSegmeent call did not use a strictly-increasing ID.</p>
</td>
        </tr>
        <tr id="ConsumerClosedReason.INVALID_PACKET">
<td><h3 id="ConsumerClosedReason.INVALID_PACKET" class="add-link hide-from-toc">INVALID_PACKET</h3></td>
            <td><code>3</code></td>
            <td><p>The client sent an invalid Packet.</p>
</td>
        </tr>
</table>

### ProducerClosedReason [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ProducerClosedReason data-text="ProducerClosedReason"}
Type: <code>uint32</code>

*Defined in [fuchsia.media2/reasons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media2/reasons.fidl;l=8)*
<p>Used to indicate why a producer has closed a stream sink connection.
TODO(dalesat): Expand this enum as needed.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ProducerClosedReason.REQUESTED_BY_CLIENT">
<td><h3 id="ProducerClosedReason.REQUESTED_BY_CLIENT" class="add-link hide-from-toc">REQUESTED_BY_CLIENT</h3></td>
            <td><code>1</code></td>
            <td><p>The producer's client requested that the connection be closed.</p>
</td>
        </tr>
</table>



## **UNIONS**

### RealOrStreamTime [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealOrStreamTime data-text="RealOrStreamTime"}
*Defined in [fuchsia.media2/transport.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media2/transport.fidl;l=47)*
<p>Specifies a real time or a stream time. Real time is expressed using a
system monotonic or reference clock time. Stream time is expressed either as
a duration or as a packet timestamp in the relevant units. This type is used
when a transport control operation is to occur using a time value that is
meaningful when the transport is progressing.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealOrStreamTime.asap">
<td><h3 id="RealOrStreamTime.asap" class="add-link hide-from-toc">1</h3></td>
            <td><code>asap</code></td>
            <td>
                <code><a class='link' href='#Asap'>Asap</a></code>
            </td>
            <td><p>As soon as possible.</p>
</td>
        </tr>
        <tr id="RealOrStreamTime.system_time">
<td><h3 id="RealOrStreamTime.system_time" class="add-link hide-from-toc">2</h3></td>
            <td><code>system_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>Real time according to the system monotonic clock.</p>
</td>
        </tr>
        <tr id="RealOrStreamTime.reference_time">
<td><h3 id="RealOrStreamTime.reference_time" class="add-link hide-from-toc">3</h3></td>
            <td><code>reference_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>Real time according to the relevant reference clock. If no reference
clock (other than the system clock) is relevant, this is equivalent to
<code>system_time</code>.</p>
</td>
        </tr>
        <tr id="RealOrStreamTime.stream_time">
<td><h3 id="RealOrStreamTime.stream_time" class="add-link hide-from-toc">4</h3></td>
            <td><code>stream_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Stream time expressed as a duration (nanoseconds).</p>
</td>
        </tr>
        <tr id="RealOrStreamTime.packet_timestamp">
<td><h3 id="RealOrStreamTime.packet_timestamp" class="add-link hide-from-toc">5</h3></td>
            <td><code>packet_timestamp</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Stream time expressed in the same timestamps that are used on the
relevant packets.</p>
</td>
        </tr>
</table>

### RealTime [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealTime data-text="RealTime"}
*Defined in [fuchsia.media2/transport.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media2/transport.fidl;l=16)*
<p>Specifies a real time using a system monotonic or reference clock time or an
option specifying ‘as soon as possible’. This type is used when a transport
control operation is to occur using a time value that is meaningful when the
transport is stopped.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealTime.asap">
<td><h3 id="RealTime.asap" class="add-link hide-from-toc">1</h3></td>
            <td><code>asap</code></td>
            <td>
                <code><a class='link' href='#Asap'>Asap</a></code>
            </td>
            <td><p>As soon as possible.</p>
</td>
        </tr>
        <tr id="RealTime.system_time">
<td><h3 id="RealTime.system_time" class="add-link hide-from-toc">2</h3></td>
            <td><code>system_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>Real time according to the system monotonic clock.</p>
</td>
        </tr>
        <tr id="RealTime.reference_time">
<td><h3 id="RealTime.reference_time" class="add-link hide-from-toc">3</h3></td>
            <td><code>reference_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>Real time according to the relevant reference clock. If no reference
clock (other than the system clock) is relevant, this is equivalent to
<code>system_time</code>.</p>
</td>
        </tr>
</table>

### StreamTime [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StreamTime data-text="StreamTime"}
*Defined in [fuchsia.media2/transport.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.media2/transport.fidl;l=33)*
<p>Specifies a stream time either as a duration or as a packet timestamp in the
relevant timestamp units. This type is used when a transport control
operation is to define a positional offset value that is relative to the
beginning of the stream.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StreamTime.stream_time">
<td><h3 id="StreamTime.stream_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>stream_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Stream time expressed as a duration (nanoseconds).</p>
</td>
        </tr>
        <tr id="StreamTime.packet_timestamp">
<td><h3 id="StreamTime.packet_timestamp" class="add-link hide-from-toc">2</h3></td>
            <td><code>packet_timestamp</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Stream time expressed in the same timestamps that are used on the
relevant packets.</p>
</td>
        </tr>
</table>



