<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.mediacodec

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## CodecFactory {#CodecFactory}
*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=291)*
<p>CodecFactory</p>
<p>The purpose of the media::CodecFactory interface is to create
media::StreamProcessor instances for decoders and encoders.</p>
<p>The interface methods don't attempt to homogenize all codec types,
preferring to have a separate dedicated message for decoders.</p>


### AttachLifetimeTracking {#CodecFactory.AttachLifetimeTracking}

<p>AttachLifetimeTracking:</p>
<p>Attach an eventpair endpoint to the next Create{X}(), so that the
codec_end will be closed when the number of buffers allocated reaches
'buffers_remaining'.  Multiple eventpair endpoints can be attached per
create, with an enforced limit of
CODEC_FACTORY_LIFETIME_TRACKING_EVENTPAIR_PER_CREATE_MAX.</p>
<p>The lifetime signalled by this event is intended to track all resources
used by the codec, including sysmem-allocated buffers created internally
by the codec.  The sysmem buffer collections visible to the client, for
input and output buffers, are not included in the resources tracked
here, because those can be tracked separately via
fuchsia.sysmem.BufferCollection.AttachLifetimeTracking().  It is
permitted to send a duplicate of codec_end to both this
AttachLifetimeTracking() and also to
fuchsia.sysmem.BufferCollection.AttachLifetimeTracking().
The ZX_EVENTPAIR_PEER_CLOSED will happen when both/all lifetimes are
fully over.  This conveniently avoids needing multiple separate async
waits by the client.</p>
<p>In the case of server process crashes, or failure of a codec to plumb
codec_end to sysmem, ZX_EVENTPAIR_PEER_CLOSED signalled on the peer of
codec_end may occur shortly before all resources are freed.</p>
<p>A maximum of CODEC_FACTORY_LIFETIME_TRACKING_EVENTPAIR_PER_CREATE_MAX
calls to AttachLifetimeTracking() are allowed
before any Create{X}().  There is no way to cancel an attach short of
closing the CodecFactory channel.  Closing the client end of the
eventpair doesn't subtract from the number of pending attach(es).  For
this reason, it can be good to only send attach message(s) immediately
before the relevant Create{X}(), when it's known by the client that both
the attach message(s) and the Create{X}() messages will be sent.</p>
<p>Closing the client's end doesn't result in any action by the server.
If the server listens to events from the client end at all, it is for
debug logging only.</p>
<p>The server intentionally doesn't &quot;trust&quot; any bits signalled by the
client.  This mechanism intentionally uses only ZX_EVENTPAIR_PEER_CLOSED
which can't be triggered early, and is only triggered when all handles
to codec_end are closed.  No meaning is associated with any of the other
signal bits, and clients should functionally ignore any other signal
bits on either end of the eventpair or its peer.</p>
<p>The codec_end may lack ZX_RIGHT_SIGNAL or ZX_RIGHT_SIGNAL_PEER, but must
have ZX_RIGHT_DUPLICATE (and must have ZX_RIGHT_TRANSFER to transfer
without causing CodecFactory channel failure).</p>



#### Request {#CodecFactory.AttachLifetimeTracking_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>codec_end</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


### CreateDecoder {#CodecFactory.CreateDecoder}

<p>CreateDecoder:</p>
<p>decoder_params - See CreateDecoder_Params comments for required
and optional parameters for creating a decoder.</p>
<p>decoder - a Codec.NewRequest() which will hopefully be connected to
a Codec server, or the Codec channel will get closed if no suitable
codec can be found.  We don't return any additional Codec-specific
status here because finding the Codec is allowed to be fully async, so
we don't necessarily yet know on return from this method which Codec
will be selected, if any.</p>
<p>Rough sequence to create a decoder:</p>
<p>factory = ConnectToEnvironmentService(CodecFactory);
CreateDecoder_Params params;
[fill out params]
CreateDecoder(params, decoder_request);</p>
<p>See use_media_decoder code for more detail.</p>



#### Request {#CodecFactory.CreateDecoder_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>decoder_params</code></td>
            <td>
                <code><a class='link' href='#CreateDecoder_Params'>CreateDecoder_Params</a></code>
            </td>
        </tr>
        <tr>
            <td><code>decoder</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#StreamProcessor'>StreamProcessor</a>&gt;</code>
            </td>
        </tr>
</table>


### CreateEncoder {#CodecFactory.CreateEncoder}

<p>CreateEncoder:</p>
<p>encoder_params - See CreateEncoder_Params comments for required
and optional parameters for creating a decoder.</p>
<p>encoder - a Codec.NewRequest() which will hopefully be connected to
a Codec server, or the Codec channel will get closed if no suitable
codec can be found.  We don't return any additional Codec-specific
status here because finding the Codec is allowed to be fully async, so
we don't necessarily yet know on return from this method which Codec
will be selected, if any.</p>



#### Request {#CodecFactory.CreateEncoder_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>encoder_params</code></td>
            <td>
                <code><a class='link' href='#CreateEncoder_Params'>CreateEncoder_Params</a></code>
            </td>
        </tr>
        <tr>
            <td><code>encoder</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#StreamProcessor'>StreamProcessor</a>&gt;</code>
            </td>
        </tr>
</table>


### OnCodecList {#CodecFactory.OnCodecList}

<p>Driver-based local CodecFactory(s) will send this once shortly after the
main CodecFactory connects to the driver-local CodecFactory.</p>
<p>For now, the main CodecFactory will not send this.</p>
<p>A SW-based local CodecFactory(s) will not send this event.</p>
<p>Each codec in the list must be separately-described, for clean aggregation.</p>




#### Response {#CodecFactory.OnCodecList_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>codecs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CodecDescription'>CodecDescription</a>&gt;[256]</code>
            </td>
        </tr>
</table>


## **STRUCTS**

### CodecDescription  {#CodecDescription data-text="CodecDescription"}
*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=247)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CodecDescription.codec_type">
            <td><code>codec_type</code></td>
            <td>
                <code><a class='link' href='#CodecType'>CodecType</a></code>
            </td>
            <td><p>Decoder or encoder.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CodecDescription.mime_type">
            <td><code>mime_type</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>The mime type of the compressed format.  For decoders this is the mime
type of the input.  For encoders, this is the mime type of the output.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CodecDescription.can_stream_bytes_input">
            <td><code>can_stream_bytes_input</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>For each of these fields, the default is the most-capable setting, but
if a codec doesn't support the most-capable behavior, then the codec
must override the default.</p>
</td>
            <td>true</td>
        </tr>
        <tr id="CodecDescription.can_find_start">
            <td><code>can_find_start</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>true</td>
        </tr>
        <tr id="CodecDescription.can_re_sync">
            <td><code>can_re_sync</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>true</td>
        </tr>
        <tr id="CodecDescription.will_report_all_detected_errors">
            <td><code>will_report_all_detected_errors</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>true</td>
        </tr>
        <tr id="CodecDescription.is_hw">
            <td><code>is_hw</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>true</td>
        </tr>
        <tr id="CodecDescription.split_header_handling">
            <td><code>split_header_handling</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>true</td>
        </tr>
</table>


## **ENUMS**

### CodecType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CodecType data-text="CodecType"}
Type: <code>uint32</code>

*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=239)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CodecType.DECODER">
<td><h3 id="CodecType.DECODER" class="add-link hide-from-toc">DECODER</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="CodecType.ENCODER">
<td><h3 id="CodecType.ENCODER" class="add-link hide-from-toc">ENCODER</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### SecureMemoryMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SecureMemoryMode data-text="SecureMemoryMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=23)*
<p>Whether buffers need to be secure.  If not specified, the default is OFF.</p>
<p>This enum may have additional values added later; code handling this type
should be written with this in mind.  For example, in C++, having a
&quot;default&quot; case in any switch statement on this type will avoid compilation
warnings/errors when a new value is added.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SecureMemoryMode.OFF">
<td><h3 id="SecureMemoryMode.OFF" class="add-link hide-from-toc">OFF</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="SecureMemoryMode.ON">
<td><h3 id="SecureMemoryMode.ON" class="add-link hide-from-toc">ON</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### CreateDecoder_Params  {#CreateDecoder_Params data-text="CreateDecoder_Params"}


*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=30)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CreateDecoder_Params.input_details">
<td><h3 id="CreateDecoder_Params.input_details" class="add-link hide-from-toc">1</h3></td>
            <td><code>input_details</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#FormatDetails'>FormatDetails</a></code>
            </td>
            <td><p>Input mime type for a decoder.</p>
<p>The recognized mime types for now:
video/h264
video/vp9
audio/aac
input_details.oob_bytes must be an AudioSpecificConfig() as defined
by AAC spec.
audio/sbc
input_details.oob_bytes must be Codec Specific Information Elements
for SBC as defined by the A2DP spec.</p>
</td>
        </tr>
        <tr id="CreateDecoder_Params.promise_separate_access_units_on_input">
<td><h3 id="CreateDecoder_Params.promise_separate_access_units_on_input" class="add-link hide-from-toc">2</h3></td>
            <td><code>promise_separate_access_units_on_input</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>This must be true in order for the client to be permitted to put a
timestamp on an input packet, which is in turn required to get any
timestamps on any output packets.</p>
<p>It is always legal to provide separate Access Units (henceforth AUs) to a
decoder, but this boolean must be true for a decoder to accept and
propagate timestamp values.</p>
<p>This must be true when creating a video encoder, or the CodecFactory
channel will close.</p>
<p>If not set, interpreted as false.</p>
</td>
        </tr>
        <tr id="CreateDecoder_Params.require_can_stream_bytes_input">
<td><h3 id="CreateDecoder_Params.require_can_stream_bytes_input" class="add-link hide-from-toc">3</h3></td>
            <td><code>require_can_stream_bytes_input</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Require that the selected codec be capable of accepting input where
AUs are not separated into separate packets.</p>
<p>This does not imply that the decoder can find the start of the first AU;
for that see require_can_find_start.  This does not imply that the decoder
can re-sync on its own if the stream data is damaged; for that see
require_can_re_sync.</p>
<p>If both promise_separate_access_units_on_input and
require_can_stream_bytes_input are true, the CodecFactory channel will
close.</p>
<p>If this is false, the client must feed separate AUs on the fuchsia.ui.input.  This
must be false for a video encoder, and if true the CodecFactory channel
will close.</p>
<p>Unless a client demands a decoder capable of taking concatenated AUs
(require_can_stream_bytes_input true), the client must feed a decoder
separate AUs.  This means the client cannot have parts of two separate AUs
in the same packet, unless require_can_stream_bytes_input is true.</p>
<p>If not set, interpreted as false.</p>
</td>
        </tr>
        <tr id="CreateDecoder_Params.require_can_find_start">
<td><h3 id="CreateDecoder_Params.require_can_find_start" class="add-link hide-from-toc">4</h3></td>
            <td><code>require_can_find_start</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>A decoder is allowed to be capable of streaming bytes but not capable of
searching for the start of the first usable AU.  To require both, set both
require_can_stream_bytes_input and require_can_find_start.  Setting
require_can_find_start without require_can_stream_bytes_input is invalid.</p>
<p>With require_can_stream_bytes_input true but require_can_find_start false,
the client must start the first packet with the start of an AU, but can
send a stream of bytes after that.</p>
<p>If not set, interpreted as false.</p>
</td>
        </tr>
        <tr id="CreateDecoder_Params.require_can_re_sync">
<td><h3 id="CreateDecoder_Params.require_can_re_sync" class="add-link hide-from-toc">5</h3></td>
            <td><code>require_can_re_sync</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>On problematic input data, all decoders are expected to at least be able to
close the channel rather than getting stuck in a failed and/or broken
state.</p>
<p>A decoder returned from a request with require_can_re_sync is potentially
able to handle damaged input without closing the Codec channel.  Such a
Codec is encouraged, but not required, to also satisfy requirements of
require_report_all_detected_errors.</p>
<p>If not set, interpreted as false.</p>
</td>
        </tr>
        <tr id="CreateDecoder_Params.require_report_all_detected_errors">
<td><h3 id="CreateDecoder_Params.require_report_all_detected_errors" class="add-link hide-from-toc">6</h3></td>
            <td><code>require_report_all_detected_errors</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Sometimes a client would rather fail an overall use of a decoder than fail
to notice data corruption.  For such scenarios, the client can specify
require_report_all_detected_errors.  For any codec returned from a
request with require_report_all_detected_errors set, on detection of
any input data corruption the codec will report in one or more of these
ways:</p>
<ul>
<li>closing the Codec channel</li>
<li>OnStreamFailed()</li>
<li>error_detected_before</li>
<li>error_detected_during</li>
</ul>
<p>If false, a codec may silently skip past corrupted input data.</p>
<p>No decoder can detect all corruption, because some corruption can look like
valid stream data.  This requirement is only to request a codec that
is written to attempt to detect <em>and report</em> input stream corruption.</p>
<p>This flag is not intended to be 100% bulletproof.  If a client needs robust
assurance that <em>all</em> detectable stream corruption is <em>always</em> detected,
this flag is not enough of a guarantee to achieve that.  Since some stream
corruption is inherently non-detectable in any case, such a client should
consider using stronger techniques upstream to ensure that corruption can
be detected with the needed probability very close to 1.</p>
<p>This flag being true doesn't imply anything about whether the codec will
discard damaged data vs. producing corresponding damaged output.  Only that
the codec will set error_detected_* bools to true when appropriate.</p>
<p>Regardless of this setting, not all timestamp_ish values provided on input
are guaranteed to show up on output.</p>
<p>If not set, interpreted as false.</p>
</td>
        </tr>
        <tr id="CreateDecoder_Params.require_hw">
<td><h3 id="CreateDecoder_Params.require_hw" class="add-link hide-from-toc">7</h3></td>
            <td><code>require_hw</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, require that the returned codec is HW-accelerated.  See also
<code>require_sw</code>.</p>
<p>If not set, interpreted as false.</p>
</td>
        </tr>
        <tr id="CreateDecoder_Params.permit_lack_of_split_header_handling">
<td><h3 id="CreateDecoder_Params.permit_lack_of_split_header_handling" class="add-link hide-from-toc">8</h3></td>
            <td><code>permit_lack_of_split_header_handling</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>permit_lack_of_split_header_handling</p>
<p>This field is a temporary field that will be going away.</p>
<p>TODO(dustingreen): Remove this field once we're down to zero codecs with
problems handling split headers.</p>
<p>By default, a Codec instance is required to handle &quot;split headers&quot;, meaning
that a client is allowed to deliver parts of an AU one byte at a time,
including parts near the beginning of the AU, and the codec is required to
tolerate and handle that properly.  However, unfortunately not all codecs
properly support split headers.  If a client is willing to permit such a
codec to be used, the client can set this to true.  Clients are not
encouraged to set this, but setting it may be necessary to find a codec for
some formats <em>for now</em>.  If a client sets this to true, the client should
deliver data of each AU with many contiguous non-split bytes from the start
of each AU.  The client is not strictly required to deliver one AU at a
time, only to ensure that either all the AU bytes are in a single packet or
that many bytes at the start of each AU are in a single packet.</p>
<p>The specification for how a client should use this and how a client should
behave if setting this to true is intentionally vague, because lack of
support for header splitting is not ideal, and is expected to be
temporary, and all codecs should handle split headers in the long run.
The main intent of this field is to avoid giving an innocent client using
default value of false here a codec that can't properly handle split
headers.  This is not an attempt at a mechanism to fully work around a
codec that doesn't handle split headers.</p>
<p>If not set, interpreted as false.</p>
</td>
        </tr>
        <tr id="CreateDecoder_Params.secure_output_mode">
<td><h3 id="CreateDecoder_Params.secure_output_mode" class="add-link hide-from-toc">9</h3></td>
            <td><code>secure_output_mode</code></td>
            <td>
                <code><a class='link' href='#SecureMemoryMode'>SecureMemoryMode</a></code>
            </td>
            <td><p>If set to ON, the decoder must support secure buffers on output, and
must reject non-secure buffers on output.</p>
<p>If set to OFF or not set, the created decoder will reject secure buffers
on output by closing the StreamProcessor channel.</p>
<p>If secure_input_mode ON, secure_output_mode must also be ON.</p>
</td>
        </tr>
        <tr id="CreateDecoder_Params.secure_input_mode">
<td><h3 id="CreateDecoder_Params.secure_input_mode" class="add-link hide-from-toc">10</h3></td>
            <td><code>secure_input_mode</code></td>
            <td>
                <code><a class='link' href='#SecureMemoryMode'>SecureMemoryMode</a></code>
            </td>
            <td><p>If set to ON, the decoder must support secure buffers on input and must
reject non-secure buffers on input.</p>
<p>If set to OFF or not set, the created decoder will reject secure buffers
on input by closing the StreamProcessor channel.</p>
<p>If secure_input_mode ON, secure_output_mode must also be ON.</p>
</td>
        </tr>
        <tr id="CreateDecoder_Params.require_sw">
<td><h3 id="CreateDecoder_Params.require_sw" class="add-link hide-from-toc">11</h3></td>
            <td><code>require_sw</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, require that the returned codec is entirely SW-based, not
HW-accelerated (other than possibly using vector CPU instructions).
This can be useful for testing purposes or other special scenarios, but
is not recommended for performance-sensitive scenarios.  Also, some
builds may lack a SW-based decoder for some formats.  See also
<code>require_hw</code>.</p>
<p>If not set, interpreted as false.</p>
</td>
        </tr>
</table>

### CreateEncoder_Params  {#CreateEncoder_Params data-text="CreateEncoder_Params"}


*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=224)*
<p>Parameters used to request an encoder.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CreateEncoder_Params.input_details">
<td><h3 id="CreateEncoder_Params.input_details" class="add-link hide-from-toc">1</h3></td>
            <td><code>input_details</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#FormatDetails'>FormatDetails</a></code>
            </td>
            <td><p>The format of the uncompressed input data.</p>
<p>This field should be a raw mime_type (e.g. 'video/raw') and uncompressed
format details for the encoder to use when reading buffers.</p>
<p>To be elibigible an encoder must support the input format.</p>
</td>
        </tr>
        <tr id="CreateEncoder_Params.require_hw">
<td><h3 id="CreateEncoder_Params.require_hw" class="add-link hide-from-toc">2</h3></td>
            <td><code>require_hw</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, require that the returned codec is HW-accelerated.</p>
<p>If not set, interpreted as false.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="CODEC_FACTORY_CODEC_LIST_SIZE_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=281">CODEC_FACTORY_CODEC_LIST_SIZE_MAX</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Constrain the length of the codec list.</p>
</td>
        </tr>
        <tr id="CODEC_FACTORY_LIFETIME_TRACKING_EVENTPAIR_PER_CREATE_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=278">CODEC_FACTORY_LIFETIME_TRACKING_EVENTPAIR_PER_CREATE_MAX</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>More than this many calls to AttachLifetimeTracking()
without a Create{X}() call will result in CodecFactory channel closing from
the server end.</p>
</td>
        </tr>
        <tr id="CODEC_FACTORY_MAX_MIME_TYPE_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=245">CODEC_FACTORY_MAX_MIME_TYPE_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Constrain the mime_type to a size that won't cause problems.</p>
</td>
        </tr>
</table>
