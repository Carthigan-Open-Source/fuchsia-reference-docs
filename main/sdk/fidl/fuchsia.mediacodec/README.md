<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.mediacodec

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## CodecFactory {#CodecFactory}
*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=698)*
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
                <code>server_end:<a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#StreamProcessor'>StreamProcessor</a></code>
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
                <code>server_end:<a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#StreamProcessor'>StreamProcessor</a></code>
            </td>
        </tr>
</table>


### GetDetailedCodecDescriptions {#CodecFactory.GetDetailedCodecDescriptions}

<p>A client should call |GetDetailedCodecDescriptions()| to get a list of
codecs supported either by software implementations or by underlying hardware.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#CodecFactory.GetDetailedCodecDescriptions_Request}

&lt;EMPTY&gt;


#### Response {#CodecFactory.GetDetailedCodecDescriptions_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CodecFactoryGetDetailedCodecDescriptionsResponse'>CodecFactoryGetDetailedCodecDescriptionsResponse</a></code>
            </td>
        </tr>
</table>

### OnCodecList {#CodecFactory.OnCodecList}

<p>Driver-based local CodecFactory(s) will send this once shortly after the
main CodecFactory connects to the driver-local CodecFactory.</p>
<p>For now, the main CodecFactory will not send this.</p>
<p>A SW-based local CodecFactory(s) will not send this event.</p>
<p>Each codec in the list must be separately-described, for clean aggregation.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 11</span> <span class="fidl-attribute fidl-version">Added: 7</span></div>




#### Response {#CodecFactory.OnCodecList_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>codecs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CodecDescription'>CodecDescription</a>&gt;:256</code>
            </td>
        </tr>
</table>


## **STRUCTS**

### CodecDescription  {#CodecDescription data-text="CodecDescription"}
*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=371)*
<p>Deprecated.</p>
<p>Rather than listening for OnCodecList, clients needing codec information prior to just
requesting a codec with CodecFactory.CreateDecoder or CodecFactory.CreateEncoder should instead
use GetDetailedCodecDescriptions to get the DetailedCodecDescription table instead, which has
per-profile-entry equivalents of all these fields.  Clients with no real need for codec
information prior to requesting a codec can call CodecFactory.CreateDecoder or
CodecFactory.CreateEncoder with relevant requirements set in that request, and then
StreamProcessor.Sync to see if a codec was actually created successfully.</p>
<p>In contrast to OnCodecList which uses FIDL structs (due to ordering of historical events),
GetDetailedCodecDescriptions uses FIDL tables so is not expected to need to be deprecated, since
we can add new table fields as needed, and gradually deprecate old table fields if appropriate,
without deprecating the whole thing.</p>
<p>Per-codec servers do not need to fill out this struct or send OnCodecList, as the main
CodecFactory will construct the OnCodecList info from the GetDetailedCodecDescriptions info, so
that each codec can (optionally) stop sending OnCodecList immediately, rather than having to
wait for all clients to stop listening to OnCodecList, which may take a while.  All codecs <em>do</em>
need to implement GetDetailedCodecDescriptions however.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 11</span> <span class="fidl-attribute fidl-version">Added: 7</span></div>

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
                <code>string:256</code>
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

*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=326)*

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

*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=25)*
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

### CodecFactoryGetDetailedCodecDescriptionsResponse  {#CodecFactoryGetDetailedCodecDescriptionsResponse data-text="CodecFactoryGetDetailedCodecDescriptionsResponse"}


*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=719)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CodecFactoryGetDetailedCodecDescriptionsResponse.codecs">
<td><h3 id="CodecFactoryGetDetailedCodecDescriptionsResponse.codecs" class="add-link hide-from-toc">1</h3></td>
            <td><code>codecs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DetailedCodecDescription'>DetailedCodecDescription</a>&gt;:256</code>
            </td>
            <td></td>
        </tr>
</table>

### CreateDecoder_Params  {#CreateDecoder_Params data-text="CreateDecoder_Params"}


*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=32)*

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
the codec will set error_detected_&#42; bools to true when appropriate.</p>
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
        <tr id="CreateDecoder_Params.require_supports_dynamic_buffers">
<td><h3 id="CreateDecoder_Params.require_supports_dynamic_buffers" class="add-link hide-from-toc">12</h3></td>
            <td><code>require_supports_dynamic_buffers</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, require that the created codec supports dynamic buffers.
See also
<code>[fuchsia.mediacodec/DetailedCodecDescription.supports_dynamic_buffers]</code>.</p>
<p>Support for dynamic buffers doesn't imply support for non-sysmem
buffers.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="CreateDecoder_Params.force_new_buffers_for_new_dimensions">
<td><h3 id="CreateDecoder_Params.force_new_buffers_for_new_dimensions" class="add-link hide-from-toc">13</h3></td>
            <td><code>force_new_buffers_for_new_dimensions</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>This field is only meaningful for video decoders. If this is set to
true, require_supports_dynamic_buffers must also be set to true.</p>
<p>The default when this field isn't set is false, which avoids buffer
reallocation on mid-stream dimensions changes as long as (a) the decoder
implements re-use of existing buffers and (b) the new image size in
bytes still fits within the existing buffer size in bytes.</p>
<p>Dimensions changes, both up and down, are extremely common in practice
for nearly all streaming scenarios (RTC or not). It's quite common for a
stream to lower dimensions to help ride out network conditions and/or an
image complexity spike, then raise the dimensions back up once
conditions improve. By keeping the larger buffers (only allocating new
buffers when the image size in bytes (or in width and height considered
separately) exceeds the high-water mark seen so far), this lowers the
risk of jank for most mid-stream dimension switches.</p>
<p>When this is set to true, <em>some</em> HW video decoders may be able to avoid
buffer reallocation in some cases by using the same ImageFormat.size
with a compensating ImageFormat.display_rect. However, not all HW video
decoders can do this (not all allow specifying a large stride for a
narrow image for HW video decoder output).</p>
<p>A video decoder may use force_new_buffers_for_new_dimensions as part of
determining how the video decoder sets sysmem constraints, and this in
turn may impact how a small frame in a larger buffer is formatted and
how its ImageFormat.size is reported to the client. Video decoders are
strongly encouraged to fill out ImageFormat.valid_size to be the
bitstream-specified coded size, regardless of how the ImageFormat.size
is determined. Video decoders must report a consistent (with the
bitstream) and correct ImageFormat.display_rect regardless of how
ImageFormat.size is determined.</p>
<p>true: a given buffer has fixed dimensions (ImageFormat.size) and stride
(ImageFormat.bytes_per_row) for lifetime of the buffer; if current
buffers don't have sufficient dimensions (width and height considered
separately) and sufficient bytes_per_row, new buffers will be requested
by the video decoder.</p>
<p>false: a given buffer can be re-used to hold any image dimensions (any
ImageFormat.size) that are small enough to fit in the buffer (and
consistent with aggregated sysmem constraints); the bytes_per_row can
also change when the buffer is re-used (consistent with aggregated
sysmem constraints) - if current buffers are too small (in bytes), new
buffers will be requested</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="CreateDecoder_Params.codec_specifier">
<td><h3 id="CreateDecoder_Params.codec_specifier" class="add-link hide-from-toc">14</h3></td>
            <td><code>codec_specifier</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>If set to a value obtained from
<code>[fuchsia.mediacodec/DetailedCodecDescription.codec_specifier]</code>, the
create request will create the specified codec or fail. The client
should still set other fields in this table as appropriate, so that the
codec factory can ensure that the codec will meet the client's
requirements (and to convey oob_bytes as needed). More than one codec
reported by from <code>[fuchsia.mediacodec/DetailedCodecDescription]</code> can
have the same codec_specifier iff the underlying implementation is the
same. A codec implementation may change its codec_specifier(s) each
boot, whether updated to a new implementation version or not. A
codec_specifier value is unique per boot and codec implementation.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### CreateEncoder_Params  {#CreateEncoder_Params data-text="CreateEncoder_Params"}


*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=297)*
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
        <tr id="CreateEncoder_Params.codec_specifier">
<td><h3 id="CreateEncoder_Params.codec_specifier" class="add-link hide-from-toc">3</h3></td>
            <td><code>codec_specifier</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>If set to a value obtained from
<code>[fuchsia.mediacodec/DetailedCodecDescription.codec_specifier]</code>, the
create request will create the specified codec or fail. The client
should still set other fields in this table as appropriate, so that the
codec factory can ensure that the codec will meet the client's
requirements (and to convey oob_bytes as needed). More than one codec
reported by from <code>[fuchsia.mediacodec/DetailedCodecDescription]</code> can
have the same codec_specifier iff the underlying implementation is the
same. A codec implementation may change its codec_specifier(s) each
boot, whether updated to a new implementation version or not.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### DecoderProfileDescription  {#DecoderProfileDescription data-text="DecoderProfileDescription"}


*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=413)*
<p>Specification of the supported parameters of a given video decoder.</p>
<p>Fields in this table with the same name as fields in CodecDescription have the same meaning as
the fields in the CodecDescription struct when the corresponding field in this table is set.</p>
<p>When a corresponding field is un-set, each of these fields is interpreted according to the
corresponding doc comment on the field in this table (doc comments on fields in the
CodecDescription struct re. struct field defaults are not relevant to the interpretation of
un-set fields of this table).</p>
<p>For video decoders, the following is always required:</p>
<ul>
<li>Handling split input payload (distinct from split header), when an input frame is too large
for a single input buffer.  The next portion (possibly the remainder) of the timstamped
input chunk is delivered in the next input packet.</li>
</ul>
<p>For audio decoders, the following is always required:</p>
<ul>
<li>Concatenation of multiple compressed audio chunks via the input is always permitted.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DecoderProfileDescription.profile">
<td><h3 id="DecoderProfileDescription.profile" class="add-link hide-from-toc">1</h3></td>
            <td><code>profile</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#CodecProfile'>CodecProfile</a></code>
            </td>
            <td><p>The codec profile that this decoder supports. If the client wants to use this
profile, the requirements specified in this table must be adhered to.</p>
</td>
        </tr>
        <tr id="DecoderProfileDescription.min_image_size">
<td><h3 id="DecoderProfileDescription.min_image_size" class="add-link hide-from-toc">2</h3></td>
            <td><code>min_image_size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>The minimum image size this decoder supports for the given |profile|.
Decoders must set this field, and this field must specify a size that is
&gt;= the min size defined for the profile in the codec spec.</p>
<p>This size refers to the pixel layout in memory, not the display_rect which can be smaller
than the fuchsia.Images2.ImageFormat.size / fuchsia.sysmem.ImageFormat2.coded_width/height.</p>
</td>
        </tr>
        <tr id="DecoderProfileDescription.max_image_size">
<td><h3 id="DecoderProfileDescription.max_image_size" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_image_size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>The maximum image size this decoder supports for the given |profile|.</p>
<p>Decoders must set this field, and this field must specify a size that is &lt;= the max size
defined for the profile in the codec spec.</p>
<p>This size refers to the pixel layout in memory, not the display_rect which can be smaller
than the fuchsia.Images2.ImageFormat.size / fuchsia.sysmem.ImageFormat2.coded_width/height.</p>
<p>By setting this field, a decoder is not required to fail to decode a stream that specifies a
size that is larger than the profile of the stream would normally allow. The decoder may or
may not fail to decode a stream which is not a listed profile or not within the size bounds
of a listed profile.</p>
</td>
        </tr>
        <tr id="DecoderProfileDescription.allow_encryption">
<td><h3 id="DecoderProfileDescription.allow_encryption" class="add-link hide-from-toc">4</h3></td>
            <td><code>allow_encryption</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>This |profile| entry can apply to encrypted input data. If require_encryption is false or
unset, this |profile| entry can also apply to unencrypted input data.</p>
<p>This will be un-set (even when allow_input_protection or require_input_protection are true)
until Fuchsia supports decryption as part of decode (in contrast to it being a separate step
involving protected memory in between).  When allow_encryption is false/un-set but
allow_input_protection is true, a client setting up DRM decode should set up decryption as a
separate step prior to decode with protected memory in between the decrypt and decode.</p>
</td>
        </tr>
        <tr id="DecoderProfileDescription.require_encryption">
<td><h3 id="DecoderProfileDescription.require_encryption" class="add-link hide-from-toc">5</h3></td>
            <td><code>require_encryption</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>This |profile| entry applies only when input data is encrypted.  This |profile| entry does
not apply for unencrypted input data.  Un-set is interepted as false.</p>
<p>If this is set to true and there is no profile with require_encryption false in the same
DetailedCodecDescription, then this decoder only supports encrypted input.</p>
<p>This will be un-set until Fuchsia supports decryption as part of decode (even when
allow_input_protection or require_input_protection are true).  See also allow_encryption,
allow_input_protection, require_input_protection.</p>
</td>
        </tr>
        <tr id="DecoderProfileDescription.allow_input_protection">
<td><h3 id="DecoderProfileDescription.allow_input_protection" class="add-link hide-from-toc">6</h3></td>
            <td><code>allow_input_protection</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>This |profile| entry can apply when input data delivered via protected memory.  Whether to
protect input and which protected &quot;heap&quot; to use (if protecting input) is determined during
sysmem constraints aggregation and via DRM mechanisms.  See also require_input_protection,
allow_encryption, require_encryption.</p>
</td>
        </tr>
        <tr id="DecoderProfileDescription.require_input_protection">
<td><h3 id="DecoderProfileDescription.require_input_protection" class="add-link hide-from-toc">7</h3></td>
            <td><code>require_input_protection</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>This |profile| entry applies only when input data is delivered via protected memory. Whether
to protect input and which protected &quot;heap&quot; to use (if protecting input) is determined
during sysmem constraints aggregation, and by separate DRM mechanisms.</p>
<p>If this is set to true and there is no profile with require_input_protection false in the
same DetailedCodecDescription, then this decoder only supports protected input.</p>
<p>Output protection is negotiated separately during output buffer constraints aggregation in
sysmem, and via DRM mechanisms.</p>
<p>See also allow_input_protection, allow_encryption, require_encryption.</p>
</td>
        </tr>
        <tr id="DecoderProfileDescription.can_stream_bytes_input">
<td><h3 id="DecoderProfileDescription.can_stream_bytes_input" class="add-link hide-from-toc">8</h3></td>
            <td><code>can_stream_bytes_input</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, the decoder can handle an input chunk payload (containing compressed data)
that's split across a packet boundary (between header and payload, or between payload
bytes), and the decoder can also handle more than one input chunk containing compressed
input data in a single input packet. See also split_header_handling to determine if the
decoder can also handle split headers.</p>
<p>Un-set means false.</p>
<p>While this field always indicates whether it's ok to split an input chunk across a packet
boundary or not, and this field being set always implies it's ok to have a single input
packet with bytes from more than one input chunk including when the input chunks contain
compressed input data, there is some additional somewhat-subtle meaning that differs between
video and audio decoders.</p>
<p>Audio decoders are always required to permit more than one input chunk in a single input
packet, including mulitple input chunks which each contain compressed input data (not just
prepended &quot;context&quot; headers), regardless of this field being set or unset.  For audio
decoders, this field only indicates whether splitting an input chunk across packets is
allowed.</p>
<p>Audio decoders shouldn't set split_header_handling to true unless they also set
can_stream_bytes_input to true, since allowing splitting header bytes is meaningless unless
it's allowed to split an input chunk.</p>
<p>For video decoders, if this field is un-set or false, the decoder may not be able to handle
bytes of more than one input chunk in a single input packet.  However, for all decoders
(both video and audio) it's always ok for preceding &quot;context&quot; headers such as the h264 SPS
and PPS headers to be in the same input packet as the following input chunk containing
compressed input data such as an h264 slice (for example).  A video decoder is always
required to permit continuation of an input chunk in the next packet, with the split between
header byte and compressed input data byte or between two compressed input data bytes (but
not necessarily between two header bytes; see also split_header_handling).</p>
<p>It's expected to be fairly common for a decoder to set can_stream_bytes_input to true, but
leave split_header_handling un-set or set split_header_handling to false, due to parsing
limitations in the HW, FW, or driver.  Decoders which set can_stream_bytes_input false or
leave can_stream_bytes_input un-set may be forcing input data to be re-packed in some
scenarios.  Profiles which set allow_encryption are encouraged to also set
can_stream_bytes_input if feasible, as re-packing input data can be more difficult in some
scenarios involving encryption.</p>
</td>
        </tr>
        <tr id="DecoderProfileDescription.can_find_start">
<td><h3 id="DecoderProfileDescription.can_find_start" class="add-link hide-from-toc">9</h3></td>
            <td><code>can_find_start</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, the decoder can scan forward at the start of a stream to find the start of
the first fully-present input chunk, even if the input data starts at a byte that's in the
middle of a chunk.</p>
<p>For both video and audio decoders, setting this field to true also indicates the ability to
handle (skip or only partly use) any input chunks that are not possible to decode (or not
possible to fully decode) due to lack of referenced prior data.</p>
<p>If un-set or false, the decoder may not be able to scan forward to sync up with the input
stream unless the input stream starts with the beginning of a suitable chunk.</p>
</td>
        </tr>
        <tr id="DecoderProfileDescription.can_re_sync">
<td><h3 id="DecoderProfileDescription.can_re_sync" class="add-link hide-from-toc">10</h3></td>
            <td><code>can_re_sync</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, the decoder can resynchronize with the input stream (eventually) despite a
missing input chunk, and can handle partial input chunks without failing the stream or the
StreamProcessor control connection.</p>
</td>
        </tr>
        <tr id="DecoderProfileDescription.will_report_all_detected_errors">
<td><h3 id="DecoderProfileDescription.will_report_all_detected_errors" class="add-link hide-from-toc">11</h3></td>
            <td><code>will_report_all_detected_errors</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, the decoder makes efforts to indicate partial or detected-as-missing or
detected-as-corrupt input chunks by setting error_detected_before and/or
error_detected_during as appropriate.  Even when this field is set to true, it is worth
noting that in general it is not possible for a decoder to detect all possible data
corruptions, as codecs generally aren't inclined to include error detection bits within the
stream.  This is not a replacment for a real (as in robust with high probability against
random bit flips and bit insertion/deletion) data integrity check.</p>
</td>
        </tr>
        <tr id="DecoderProfileDescription.split_header_handling">
<td><h3 id="DecoderProfileDescription.split_header_handling" class="add-link hide-from-toc">12</h3></td>
            <td><code>split_header_handling</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, the decoder can handle the bytes of any header being split across packet
boundaries.  If false or un-set, the decoder requires all header bytes of a header to be
within the same packet.</p>
<p>Starting a new packet at the spec-defined boundary between two headers that are officially
in separate input chunks is always permitted.</p>
<p>For purposes of this field, headers like the h264 SPS and PPS headers are considered
separate input chunks, and so such headers that have their own input chunk can be delivered
in a separate packet regardless of the setting of this field, and a subsequent h264 slice
header can be in yet another packet.</p>
<p>It is always permissible regardless of the setting of this field for &quot;context&quot; headers (such
as h264 SPS and PPS headers) to be delivered in the same packet as the subsequent chunk
which conveys compressed image data (such as an h264 slice).</p>
<p>Splitting a single header between oob_bytes and the stream data is never supported (as in,
never to be relied on by clients), not even when this field is set to true.</p>
<p>See also can_stream_bytes_input.</p>
<p>Video decoders with can_stream_bytes_input true but split_header_handling false can handle
continuing an chunk in the next packet when split between header and payload or between
payload bytes, and can handle bytes of more than one input chunk in a single input packet,
but cannot handle splitting a header across packets. Video decoders with
can_stream_bytes_input false and split_header_handling true cannot tolerate bytes of more
than one input chunk in a single packet, but can tolerate continuation of an input chunk in
a following packet regardless of where the split occurs (such as in the middle of an h264
SPS, PPS, or slice header).</p>
<p>Audio decoders shouldn't set split_header_handling to true unless they also set
can_stream_bytes_input to true, since for an audio decoder, allowing splitting header bytes
is meaningless (for audio decoders) unless also allowing splitting an input chunk.</p>
</td>
        </tr>
</table>

### DetailedCodecDescription  {#DetailedCodecDescription data-text="DetailedCodecDescription"}


*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=616)*
<p>Clients needing codec information prior to just requesting a codec with
CodecFactory.CreateDecoder or CodecFactory.CreateEncoder should use GetDetailedCodecDescriptions
to get this table, which has details re. the codec and the profile entries supported by the
codec.</p>
<p>Clients with no real need for codec information prior to requesting a codec can simply use
CodecFactory.CreateDecoder or CodecFactory.CreateEncoder with relevant requirements set in that
request, and then call StreamProcessor.Sync (round trip) to see if a codec was created
successfully.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DetailedCodecDescription.codec_type">
<td><h3 id="DetailedCodecDescription.codec_type" class="add-link hide-from-toc">1</h3></td>
            <td><code>codec_type</code></td>
            <td>
                <code><a class='link' href='#CodecType'>CodecType</a></code>
            </td>
            <td><p>Decoder or encoder.</p>
</td>
        </tr>
        <tr id="DetailedCodecDescription.mime_type">
<td><h3 id="DetailedCodecDescription.mime_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>mime_type</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>The mime type of the compressed format.  For decoders this is the mime
type of the input.  For encoders, this is the mime type of the output.</p>
</td>
        </tr>
        <tr id="DetailedCodecDescription.is_hw">
<td><h3 id="DetailedCodecDescription.is_hw" class="add-link hide-from-toc">3</h3></td>
            <td><code>is_hw</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If this decoder/encoder uses underlying hardware to perform its operations.</p>
</td>
        </tr>
        <tr id="DetailedCodecDescription.profile_descriptions">
<td><h3 id="DetailedCodecDescription.profile_descriptions" class="add-link hide-from-toc">4</h3></td>
            <td><code>profile_descriptions</code></td>
            <td>
                <code><a class='link' href='#ProfileDescriptions'>ProfileDescriptions</a></code>
            </td>
            <td><p>A list of profile descriptions that describe what codec profiles this
encoder/decoder supports along with requirements for using each profile.</p>
</td>
        </tr>
        <tr id="DetailedCodecDescription.supports_dynamic_buffers">
<td><h3 id="DetailedCodecDescription.supports_dynamic_buffers" class="add-link hide-from-toc">5</h3></td>
            <td><code>supports_dynamic_buffers</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, dynamic buffers are supported by the codec. See also
<code>[fuchsia.mediacodec/StreamProcessor.AddBuffer]</code> and
<code>[fuchsia.mediacodec/StreamProcessor.RemoveBuffer]</code> which are required
to use dynamic buffers.</p>
<p>Regardless of whether <code>AddBuffer</code> and <code>RemoveBuffer</code> are used (vs.
<code>SetInputBufferPartialSettings</code> / <code>SetOutputBufferPartialSettings</code>), see
<code>[fuchsia.mediacodec/StreamProcessor.EnableOldOutputBuffers]</code> and
<code>[fuchsia.mediacodec/StreamProcessor.EnableSameOutputBufferConcurrentlyInFlight]</code>
which are only permitted when <code>supports_dynamic_buffers</code> is true. Both
of those are required to achieve full bitstream spec compliance with
some video bitstream formats such as VP9 (when show_existing_frame is
used in unusual ways).</p>
<p>This does not imply support for non-sysmem-provided VMOs.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="DetailedCodecDescription.dynamic_buffers_input_max">
<td><h3 id="DetailedCodecDescription.dynamic_buffers_input_max" class="add-link hide-from-toc">6</h3></td>
            <td><code>dynamic_buffers_input_max</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Having more than this many input buffers added and not yet completely
removed under the latest buffer_lifetime_ordinal will result in async
StreamProcessor channel closure.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="DetailedCodecDescription.dynamic_buffers_output_max">
<td><h3 id="DetailedCodecDescription.dynamic_buffers_output_max" class="add-link hide-from-toc">7</h3></td>
            <td><code>dynamic_buffers_output_max</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Having more than this many output buffers added and not yet completely
removed under the latest buffer_lifetime_ordinal will result in async
StreamProcessor channel closure.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="DetailedCodecDescription.dynamic_buffers_video_decoder_output_safe">
<td><h3 id="DetailedCodecDescription.dynamic_buffers_video_decoder_output_safe" class="add-link hide-from-toc">8</h3></td>
            <td><code>dynamic_buffers_video_decoder_output_safe</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>This field is set when a codec both supports dynamic buffers and is a
video decoder. Adding this many buffers to a video decoder's output, and
ensuring that the buffers will be usable by the decoder prior to the
whole pipeline blocking on lack of availability of usable output buffers
in the decoder, will ensure that the decoder doesn't get stuck waiting
for an available output buffer. See also
<code>[fuchsia.mediacodec/StreamBufferConstraints.buffer_count_for_server_current]</code>
which may occasionally indicate a lower number of output buffers needed,
based on headers of the bitstream. However, implementers of clients may
wish to first check if the relevant headers in relevant streams are
actually set, since this can be rare in practice unfortunately, making
paying attention to buffer_count_for_server_current potentially not
actually worthwhile, depending on the expected streams' headers.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="DetailedCodecDescription.codec_specifier">
<td><h3 id="DetailedCodecDescription.codec_specifier" class="add-link hide-from-toc">9</h3></td>
            <td><code>codec_specifier</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Optionally set
<code>[fuchsia.mediacodec/CreateDecoder_Params.codec_specifier]</code> to this
string to require an instance of this specific codec. The created codec
will still be checked against other requirements specified there for the
codec to be created successfully.</p>
<p>This is only valid and specific per boot, not across boots. This allows
a discovered codec to be requested without any ambiguity, but is
intentionally not a way for clients to hard code which specific codec
implementation they want to connect to, as codec selection is by
properties / capabilities, not by specific codec implementation.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### EncoderProfileDescription  {#EncoderProfileDescription data-text="EncoderProfileDescription"}


*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=585)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EncoderProfileDescription.profile">
<td><h3 id="EncoderProfileDescription.profile" class="add-link hide-from-toc">1</h3></td>
            <td><code>profile</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#CodecProfile'>CodecProfile</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### ProfileDescriptions [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProfileDescriptions data-text="ProfileDescriptions"}
*Defined in [fuchsia.mediacodec/codec_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=594)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProfileDescriptions.decoder_profile_descriptions">
<td><h3 id="ProfileDescriptions.decoder_profile_descriptions" class="add-link hide-from-toc">1</h3></td>
            <td><code>decoder_profile_descriptions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DecoderProfileDescription'>DecoderProfileDescription</a>&gt;:256</code>
            </td>
            <td><p>A list of |DecoderProfileDescription| that describe what codec profiles this
decoder supports along with requirements that must be adhered to if the client
is to use the decoder. The CodecFactory guarantees to the client that each
|DecoderProfileDescription| within |decoder_profile_descriptions| will have an
unique |profile|.</p>
</td>
        </tr>
        <tr id="ProfileDescriptions.encoder_profile_descriptions">
<td><h3 id="ProfileDescriptions.encoder_profile_descriptions" class="add-link hide-from-toc">2</h3></td>
            <td><code>encoder_profile_descriptions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EncoderProfileDescription'>EncoderProfileDescription</a>&gt;:256</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="CODEC_FACTORY_CODEC_LIST_SIZE_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=348">CODEC_FACTORY_CODEC_LIST_SIZE_MAX</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Constrain the length of the vector indicated via <code>OnCodecList</code>, and constrain the max items in
any vector within the response from <code>GetDetailedCodecDescriptions</code>.  The overall enforced limit
for codec caps information is the max channel message size however, since nested vectors each of
max size could otherwise exceed the max channel message size.</p>
</td>
        </tr>
        <tr id="CODEC_FACTORY_LIFETIME_TRACKING_EVENTPAIR_PER_CREATE_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=342">CODEC_FACTORY_LIFETIME_TRACKING_EVENTPAIR_PER_CREATE_MAX</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>More than this many calls to AttachLifetimeTracking()
without a Create{X}() call will result in CodecFactory channel closing from
the server end.</p>
</td>
        </tr>
        <tr id="CODEC_FACTORY_MAX_CODEC_SPECIFIER_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=337">CODEC_FACTORY_MAX_CODEC_SPECIFIER_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Constrain the codec_specifier to a size that won't cause problems. Most will be substantially
shorter.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="CODEC_FACTORY_MAX_MIME_TYPE_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.mediacodec/codec_factory.fidl;l=332">CODEC_FACTORY_MAX_MIME_TYPE_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Constrain the mime_type to a size that won't cause problems. Most will be substantially shorter.</p>
</td>
        </tr>
</table>
