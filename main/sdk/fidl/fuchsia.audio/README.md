<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.audio

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## DelayWatcher {#DelayWatcher}
*Defined in [fuchsia.audio/delay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/delay.fidl;l=10)*
<p>Watches for a delay to change.</p>


### WatchDelay {#DelayWatcher.WatchDelay}

<p>The first call returns immediately with the current delay, if known.
Subsequent calls block until the delay changes. There can be at most one
outstanding call, otherwise the channel may be closed.</p>



#### Request {#DelayWatcher.WatchDelay_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DelayWatcherWatchDelayRequest'>DelayWatcherWatchDelayRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#DelayWatcher.WatchDelay_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DelayWatcherWatchDelayResponse'>DelayWatcherWatchDelayResponse</a></code>
            </td>
        </tr>
</table>

## GainControl {#GainControl}
*Defined in [fuchsia.audio/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/gain.fidl;l=39)*
<p>Enables control and monitoring of audio gain. This interface is typically a
tear-off of other interfaces.</p>
<h2>Knobs</h2>
<p>This interface exposes two orthogonal knobs:</p>
<ul>
<li>
<p>The <em>gain</em> knob controls a single value in &quot;relative decibels&quot;. A value of
0 applies no gain, positive values increase gain, and negative values
decrease gain. Depending on context, gain may be applied relative to an
input stream or relative to some absolute reference point, such as the
maximum loudness of a speaker.</p>
<p>This knob has no defined maximum or minimum value. Individual
implementations may clamp to an implementation-defined maximum value or
treat all values below an implementation-defined minimum value equivalent
to &quot;muted&quot;, but this behavior is not required.</p>
</li>
<li>
<p>The <em>mute</em> knob controls a single boolean value. When <code>true</code>, the
GainControl is muted and the effective gain is negative infinity. When
<code>false</code>, gain is controlled by the <em>gain</em> knob.</p>
</li>
</ul>
<h2>Scheduling</h2>
<p>Changes to the <em>gain</em> and <em>mute</em> knobs can be scheduled for a time in the
future. Scheduling happens on timestamps relative to a reference clock which
must be established when this protocol is created.</p>
<p>TODO(https://fxbug.dev/42176154): scheduling semantics are subject to change</p>


### SetGain {#GainControl.SetGain}

<p>Sets the gain knob.</p>



#### Request {#GainControl.SetGain_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GainControlSetGainRequest'>GainControlSetGainRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#GainControl.SetGain_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GainControl_SetGain_Result'>GainControl_SetGain_Result</a></code>
            </td>
        </tr>
</table>

### SetMute {#GainControl.SetMute}

<p>Set the mute knob.</p>



#### Request {#GainControl.SetMute_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GainControlSetMuteRequest'>GainControlSetMuteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#GainControl.SetMute_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GainControl_SetMute_Result'>GainControl_SetMute_Result</a></code>
            </td>
        </tr>
</table>

## StreamSink {#StreamSink}
*Defined in [fuchsia.audio/stream_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/stream_sink.fidl;l=12)*
<p>A packet sink for cross-process audio stream transport, implemented by audio consumers and used
by audio producers.</p>


### End {#StreamSink.End}

<p>Indicates that the end of the stream has been reached. Consumers such as audio renderers
signal their clients when the last packet before end-of-stream has been rendered, so the
client knows when to, for example, change the UI state of a player to let the user know the
content is done playing. This method is logically scoped to the current segment. A
<code>SetSegment</code> request and (typically) more packets may follow this request.</p>



#### Request {#StreamSink.End_Request}

&lt;EMPTY&gt;


### OnWillClose {#StreamSink.OnWillClose}

<p>Sent immediately before the consumer closes to indicate why the consumer is closing the
connection. After sending this event, the consumer must refrain from sending any more
messages and close the connection promptly.</p>




#### Response {#StreamSink.OnWillClose_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StreamSinkOnWillCloseRequest'>StreamSinkOnWillCloseRequest</a></code>
            </td>
        </tr>
</table>

### PutPacket {#StreamSink.PutPacket}

<p>Puts a packet to the sink.</p>



#### Request {#StreamSink.PutPacket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StreamSinkPutPacketRequest'>StreamSinkPutPacketRequest</a></code>
            </td>
        </tr>
</table>


### StartSegment {#StreamSink.StartSegment}

<p>Starts a new segment. Packets following this request and preceding the next such request
are assigned to the segment.</p>



#### Request {#StreamSink.StartSegment_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StreamSinkStartSegmentRequest'>StreamSinkStartSegmentRequest</a></code>
            </td>
        </tr>
</table>


### WillClose {#StreamSink.WillClose}

<p>Sent immediately before the producer closes to indicate why the producer is closing the
connection. After sending this request, the producer must refrain from sending any more
messages and close the connection promptly.</p>



#### Request {#StreamSink.WillClose_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StreamSinkWillCloseRequest'>StreamSinkWillCloseRequest</a></code>
            </td>
        </tr>
</table>



## **STRUCTS**

### UnspecifiedBestEffort  {#UnspecifiedBestEffort data-text="UnspecifiedBestEffort"}
*Defined in [fuchsia.audio/stream_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/stream_sink.fidl;l=109)*

&lt;EMPTY&gt;

### UnspecifiedContinuous  {#UnspecifiedContinuous data-text="UnspecifiedContinuous"}
*Defined in [fuchsia.audio/stream_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/stream_sink.fidl;l=101)*

&lt;EMPTY&gt;


## **ENUMS**

### ChannelConfig [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ChannelConfig data-text="ChannelConfig"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio/format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/format.fidl;l=40)*
<p>Spatial assignment of channels.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ChannelConfig.MONO">
<td><h3 id="ChannelConfig.MONO" class="add-link hide-from-toc">MONO</h3></td>
            <td><code>1</code></td>
            <td><p>Front.C (CENTER)</p>
</td>
        </tr>
        <tr id="ChannelConfig.STEREO">
<td><h3 id="ChannelConfig.STEREO" class="add-link hide-from-toc">STEREO</h3></td>
            <td><code>2</code></td>
            <td><p>Front.L (LEFT) | Front.R (RIGHT)</p>
</td>
        </tr>
        <tr id="ChannelConfig.QUAD">
<td><h3 id="ChannelConfig.QUAD" class="add-link hide-from-toc">QUAD</h3></td>
            <td><code>3</code></td>
            <td><p>Front.L | Front.R | Back.L | Back.R, aka “Four corners”</p>
</td>
        </tr>
        <tr id="ChannelConfig.SURROUND_3">
<td><h3 id="ChannelConfig.SURROUND_3" class="add-link hide-from-toc">SURROUND_3</h3></td>
            <td><code>4</code></td>
            <td><p>Front.L | Front.R | Back.C, aka “LRS”</p>
</td>
        </tr>
        <tr id="ChannelConfig.SURROUND_4">
<td><h3 id="ChannelConfig.SURROUND_4" class="add-link hide-from-toc">SURROUND_4</h3></td>
            <td><code>5</code></td>
            <td><p>Front.L | Front.R | Front.C | Back.C, aka “LRCS”</p>
</td>
        </tr>
        <tr id="ChannelConfig.SURROUND_5_1">
<td><h3 id="ChannelConfig.SURROUND_5_1" class="add-link hide-from-toc">SURROUND_5_1</h3></td>
            <td><code>6</code></td>
            <td><p>Front.L | Front.R | Front.C | LFE | Side.L | Side.R</p>
</td>
        </tr>
</table>

### CompressionType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CompressionType data-text="CompressionType"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio/compression.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/compression.fidl;l=22)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CompressionType.NONE">
<td><h3 id="CompressionType.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.AAC">
<td><h3 id="CompressionType.AAC" class="add-link hide-from-toc">AAC</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.AACLATM">
<td><h3 id="CompressionType.AACLATM" class="add-link hide-from-toc">AACLATM</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.AMRNB">
<td><h3 id="CompressionType.AMRNB" class="add-link hide-from-toc">AMRNB</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.AMRWB">
<td><h3 id="CompressionType.AMRWB" class="add-link hide-from-toc">AMRWB</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.APTX">
<td><h3 id="CompressionType.APTX" class="add-link hide-from-toc">APTX</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.FLAC">
<td><h3 id="CompressionType.FLAC" class="add-link hide-from-toc">FLAC</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.GSMMS">
<td><h3 id="CompressionType.GSMMS" class="add-link hide-from-toc">GSMMS</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.MP3">
<td><h3 id="CompressionType.MP3" class="add-link hide-from-toc">MP3</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.PCMALAW">
<td><h3 id="CompressionType.PCMALAW" class="add-link hide-from-toc">PCMALAW</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.PCMMULAW">
<td><h3 id="CompressionType.PCMMULAW" class="add-link hide-from-toc">PCMMULAW</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.SBC">
<td><h3 id="CompressionType.SBC" class="add-link hide-from-toc">SBC</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.VORBIS">
<td><h3 id="CompressionType.VORBIS" class="add-link hide-from-toc">VORBIS</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="CompressionType.OPUS">
<td><h3 id="CompressionType.OPUS" class="add-link hide-from-toc">OPUS</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
</table>

### GainError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GainError data-text="GainError"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/gain.fidl;l=66)*
<p>Type of errors returned by <code>GainControl</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GainError.MISSING_REQUIRED_FIELD">
<td><h3 id="GainError.MISSING_REQUIRED_FIELD" class="add-link hide-from-toc">MISSING_REQUIRED_FIELD</h3></td>
            <td><code>1</code></td>
            <td><p>A required field was not provided.</p>
</td>
        </tr>
        <tr id="GainError.UNSUPPORTED_OPTION">
<td><h3 id="GainError.UNSUPPORTED_OPTION" class="add-link hide-from-toc">UNSUPPORTED_OPTION</h3></td>
            <td><code>2</code></td>
            <td><p>A flexible field had an unsupported option. This can happen when a
client built with API version X+1 talks to a server built with API
version X.</p>
</td>
        </tr>
</table>

### SampleType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SampleType data-text="SampleType"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio/format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/format.fidl;l=24)*
<p>Expresses the type of individual audio samples.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SampleType.UINT_8">
<td><h3 id="SampleType.UINT_8" class="add-link hide-from-toc">UINT_8</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SampleType.INT_16">
<td><h3 id="SampleType.INT_16" class="add-link hide-from-toc">INT_16</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="SampleType.INT_32">
<td><h3 id="SampleType.INT_32" class="add-link hide-from-toc">INT_32</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="SampleType.FLOAT_32">
<td><h3 id="SampleType.FLOAT_32" class="add-link hide-from-toc">FLOAT_32</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="SampleType.FLOAT_64">
<td><h3 id="SampleType.FLOAT_64" class="add-link hide-from-toc">FLOAT_64</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### Compression  {#Compression data-text="Compression"}


*Defined in [fuchsia.audio/compression.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/compression.fidl;l=10)*
<p>Describes the compression applied to a stream.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Compression.type">
<td><h3 id="Compression.type" class="add-link hide-from-toc">1</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#CompressionType'>CompressionType</a></code>
            </td>
            <td><p>The type of compression applied to the stream.</p>
</td>
        </tr>
        <tr id="Compression.oob_parameters">
<td><h3 id="Compression.oob_parameters" class="add-link hide-from-toc">2</h3></td>
            <td><code>oob_parameters</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32768]</code>
            </td>
            <td><p>Opaque ‘out-of-band’ parameters describing the compression of the stream. The format of
this field is a function of the <code>CompressionType</code>. It communicates to decoders parameters
that are required to decompress the described stream. Many compression types do not require
this field.</p>
</td>
        </tr>
</table>

### DelayWatcherWatchDelayRequest  {#DelayWatcherWatchDelayRequest data-text="DelayWatcherWatchDelayRequest"}


*Defined in [fuchsia.audio/delay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/delay.fidl;l=14)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### DelayWatcherWatchDelayResponse  {#DelayWatcherWatchDelayResponse data-text="DelayWatcherWatchDelayResponse"}


*Defined in [fuchsia.audio/delay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/delay.fidl;l=14)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DelayWatcherWatchDelayResponse.delay">
<td><h3 id="DelayWatcherWatchDelayResponse.delay" class="add-link hide-from-toc">1</h3></td>
            <td><code>delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Optional. If not specified, the delay is unknown.</p>
</td>
        </tr>
</table>

### Format  {#Format data-text="Format"}


*Defined in [fuchsia.audio/format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/format.fidl;l=9)*
<p>Describes a format used for audio streams without reference to compression. Where
compression is supported, this type should be combined with <code>fuchsia.media2.Compression</code>.
An uncompressed audio stream uses LPCM encoding.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Format.sample_type">
<td><h3 id="Format.sample_type" class="add-link hide-from-toc">1</h3></td>
            <td><code>sample_type</code></td>
            <td>
                <code><a class='link' href='#SampleType'>SampleType</a></code>
            </td>
            <td><p>The type of individual samples.</p>
</td>
        </tr>
        <tr id="Format.channel_count">
<td><h3 id="Format.channel_count" class="add-link hide-from-toc">2</h3></td>
            <td><code>channel_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of samples per frame.</p>
</td>
        </tr>
        <tr id="Format.frames_per_second">
<td><h3 id="Format.frames_per_second" class="add-link hide-from-toc">3</h3></td>
            <td><code>frames_per_second</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of frames per second.</p>
</td>
        </tr>
        <tr id="Format.channel_layout">
<td><h3 id="Format.channel_layout" class="add-link hide-from-toc">4</h3></td>
            <td><code>channel_layout</code></td>
            <td>
                <code><a class='link' href='#ChannelLayout'>ChannelLayout</a></code>
            </td>
            <td><p>The spatial assignment of each channel.</p>
</td>
        </tr>
</table>

### GainControlSetGainRequest  {#GainControlSetGainRequest data-text="GainControlSetGainRequest"}


*Defined in [fuchsia.audio/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/gain.fidl;l=41)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GainControlSetGainRequest.how">
<td><h3 id="GainControlSetGainRequest.how" class="add-link hide-from-toc">1</h3></td>
            <td><code>how</code></td>
            <td>
                <code><a class='link' href='#GainUpdateMethod'>GainUpdateMethod</a></code>
            </td>
            <td><p>How to update the gain knob.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="GainControlSetGainRequest.when">
<td><h3 id="GainControlSetGainRequest.when" class="add-link hide-from-toc">2</h3></td>
            <td><code>when</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media2/'>fuchsia.media2</a>/<a class='link' href='../fuchsia.media2/#RealTime'>RealTime</a></code>
            </td>
            <td><p>When to apply this update.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### GainControlSetMuteRequest  {#GainControlSetMuteRequest data-text="GainControlSetMuteRequest"}


*Defined in [fuchsia.audio/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/gain.fidl;l=53)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GainControlSetMuteRequest.muted">
<td><h3 id="GainControlSetMuteRequest.muted" class="add-link hide-from-toc">1</h3></td>
            <td><code>muted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>New value of the mute knob.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="GainControlSetMuteRequest.when">
<td><h3 id="GainControlSetMuteRequest.when" class="add-link hide-from-toc">2</h3></td>
            <td><code>when</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media2/'>fuchsia.media2</a>/<a class='link' href='../fuchsia.media2/#RealTime'>RealTime</a></code>
            </td>
            <td><p>When to apply this update.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### GainControl_SetGain_Response  {#GainControl_SetGain_Response data-text="GainControl_SetGain_Response"}


*Defined in [fuchsia.audio/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/gain.fidl;l=50)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### GainControl_SetMute_Response  {#GainControl_SetMute_Response data-text="GainControl_SetMute_Response"}


*Defined in [fuchsia.audio/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/gain.fidl;l=62)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### Packet  {#Packet data-text="Packet"}


*Defined in [fuchsia.audio/stream_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/stream_sink.fidl;l=58)*
<p>Describes a packet delivered via <code>StreamSink</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Packet.payload">
<td><h3 id="Packet.payload" class="add-link hide-from-toc">1</h3></td>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media2/'>fuchsia.media2</a>/<a class='link' href='../fuchsia.media2/#PayloadRange'>PayloadRange</a></code>
            </td>
            <td><p>Location of the payload for this packet. This field is required.</p>
</td>
        </tr>
        <tr id="Packet.timestamp">
<td><h3 id="Packet.timestamp" class="add-link hide-from-toc">2</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='#Timestamp'>Timestamp</a></code>
            </td>
            <td><p>Timestamp indicating when this packet should be presented. Omitting this field implies an
<code>unspecified_best_effort</code> timestamp.</p>
</td>
        </tr>
        <tr id="Packet.capture_timestamp">
<td><h3 id="Packet.capture_timestamp" class="add-link hide-from-toc">3</h3></td>
            <td><code>capture_timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>Capture time for this packet as a system monotonic time value. This field is optional and
may be set by capturers to indicate when this packet was captured.</p>
</td>
        </tr>
        <tr id="Packet.flags">
<td><h3 id="Packet.flags" class="add-link hide-from-toc">4</h3></td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#PacketFlags'>PacketFlags</a></code>
            </td>
            <td><p>Flags describing the packet. Omitting this field implies all flags are clear.</p>
</td>
        </tr>
        <tr id="Packet.front_frames_to_drop">
<td><h3 id="Packet.front_frames_to_drop" class="add-link hide-from-toc">5</h3></td>
            <td><code>front_frames_to_drop</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Indicates how many frames should be dropped from the front of the output packet produced by
a decoder from this input packet. This value should only be provided for compressed streams.
If this field is omitted, no front frames should be dropped.</p>
</td>
        </tr>
        <tr id="Packet.back_frames_to_drop">
<td><h3 id="Packet.back_frames_to_drop" class="add-link hide-from-toc">6</h3></td>
            <td><code>back_frames_to_drop</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Indicates how many frames should be dropped from the back of the output packet produced by
a decoder from this input packet. This value should only be provided for compressed streams.
If this field is omitted, no back frames should be dropped.</p>
</td>
        </tr>
        <tr id="Packet.encryption_properties">
<td><h3 id="Packet.encryption_properties" class="add-link hide-from-toc">7</h3></td>
            <td><code>encryption_properties</code></td>
            <td>
                <code><a class='link' href='../fuchsia.drm/'>fuchsia.drm</a>/<a class='link' href='../fuchsia.drm/#PacketEncryptionProperties'>PacketEncryptionProperties</a></code>
            </td>
            <td><p>Describes the encryption applied to this packet. Omitting this field implies the packet is
not encrypted.</p>
</td>
        </tr>
</table>

### RampFunctionLinearSlope  {#RampFunctionLinearSlope data-text="RampFunctionLinearSlope"}


*Defined in [fuchsia.audio/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/gain.fidl;l=112)*
<p>Gain follows a linear slope over a linear domain.</p>
<p>For example, a ramp from gain -2.3dB to -1.6dB is a ramp in the linear
domain from 0.1 to 0.5. If this is applied over 4ms, then the sequence of
gain updates is:</p>
<ul>
<li>At 0ms, gain = 0.1 = -2.3dB</li>
<li>At 1ms, gain = 0.2 = -2.0dB</li>
<li>At 2ms, gain = 0.3 = -1.8dB</li>
<li>At 3ms, gain = 0.4 = -1.7dB</li>
<li>At 4ms, gain = 0.5 = -1.6dB</li>
</ul>
<p>Note that the changes in dB follow a logarithmic (not linear) curve.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### RampedGain  {#RampedGain data-text="RampedGain"}


*Defined in [fuchsia.audio/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/gain.fidl;l=88)*
<p>Describes a ramped gain command. When this command is applied, gain is
ramped from its current value to the target value, over the specified
duration, using the specified function.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RampedGain.target_gain_db">
<td><h3 id="RampedGain.target_gain_db" class="add-link hide-from-toc">1</h3></td>
            <td><code>target_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
        </tr>
        <tr id="RampedGain.duration">
<td><h3 id="RampedGain.duration" class="add-link hide-from-toc">2</h3></td>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RampedGain.function">
<td><h3 id="RampedGain.function" class="add-link hide-from-toc">3</h3></td>
            <td><code>function</code></td>
            <td>
                <code><a class='link' href='#RampFunction'>RampFunction</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RingBuffer [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RingBuffer data-text="RingBuffer"}


*Defined in [fuchsia.audio/ring_buffer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/ring_buffer.fidl;l=91)*
<p>A ring buffer of audio data.</p>
<p>Each ring buffer has a producer (who writes to the buffer) and a consumer
(who reads from the buffer). Additionally, each ring buffer is associated
with a reference clock that keeps time for the buffer.</p>
<h2>PCM Data</h2>
<p>A ring buffer of PCM audio is a window into a potentially-infinite sequence
of frames. Each frame is assigned a &quot;frame number&quot; where the first frame in
the infinite sequence is numbered 0. Frame <code>X</code> can be found at ring buffer
offset <code>(X % RingBufferFrames) * BytesPerFrame</code>, where <code>RingBufferFrames</code> is
the size of the ring buffer in frames and <code>BytesPerFrame</code> is the size of a
single frame.</p>
<h2>Concurrency Protocol</h2>
<p>Each ring buffer has a single producer and a single consumer which are
synchronized by time. At each point in time T according to the ring buffer's
reference clock, we define two functions:</p>
<ul>
<li>
<p><code>SafeWritePos(T)</code> is the lowest (oldest) frame number the producer is
allowed to write. The producer can write to this frame or to any
higher-numbered frame.</p>
</li>
<li>
<p><code>SafeReadPos(T)</code> is the highest (youngest) frame number the consumer is
allowed to read. The consumer can read this frame or any lower-numbered
frame.</p>
</li>
</ul>
<p>To prevent conflicts, we define these to be offset by one:</p>
<pre><code>SafeWritePos(T) = SafeReadPos(T) + 1
</code></pre>
<p>To avoid races, there must be a single producer, but there may be multiple
consumers. Additionally, since the producer and consumer(s) are synchronized
by <em>time</em>, we require explicit fences to ensure cache coherency: the
producer must insert an appropriate fence after each write (to flush CPU
caches and prevent compiler reordering of stores) and the consumer(s) must
insert an appropriate fence before each read (to invalidate CPU caches and
prevent compiler reordering of loads).</p>
<p>Since the buffer has finite size, the producer/consumer cannot write/read
infinitely in the future/past. We allocate <code>P</code> frames to the producer and
<code>C</code> frames to the consumer(s), where <code>P + C &lt;= RingBufferFrames</code> and <code>P</code> and
<code>C</code> are both chosen by whoever creates the ring buffer.</p>
<h2>Deciding on <code>P</code> and <code>C</code></h2>
<p>In practice, producers/consumers typically write/read batches of frames
on regular periods. For example, a producer might wake every <code>Dp</code>
milliseconds to write <code>Dp*FrameRate</code> frames, where <code>FrameRate</code> is the PCM
stream's frame rate. If a producer wakes at time T, it will spend up to the
next <code>Dp</code> period writing those frames. This means the lowest frame number it
can safely write to is <code>SafeWritePos(T+Dp)</code>, which is equivalent to
<code>SafeWritePos(T) + Dp*FrameRate</code>. The producer writes <code>Dp*FrameRate</code> frames
from the position onwards. This entire region, from <code>SafeWritePos(T)</code>
through <code>2*Dp*FrameRate</code> must be allocated to the producer at time T. Making
a similar argument for consumers, we arrive at the following constraints:</p>
<pre><code>P &gt;= 2*Dp*FrameRate
C &gt;= 2*Dc*FrameRate
RingBufferFrames &gt;= P + C
</code></pre>
<p>Hence, in practice, <code>P</code> and <code>C</code> can be derived from the batch sizes used by
the producer and consumer, where the maximum batch sizes are limited by the
ring buffer size.</p>
<h2>Defining <code>SafeWritePos</code></h2>
<p>The definition of <code>SafeWritePos</code> (and, implicitly, <code>SafeReadPos</code>) must be
provided out-of-band.</p>
<h2>Non-PCM Data</h2>
<p>Non-PCM data is handled similarly to PCM data, except positions are
expressed as &quot;byte offsets&quot; instead of &quot;frame numbers&quot;, where the infinite
sequence starts at byte offset 0.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RingBuffer.buffer">
<td><h3 id="RingBuffer.buffer" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td><p>The actual ring buffer. The sum of <code>producer_bytes</code> and <code>consumer_bytes</code>
must be &lt;= <code>buffer.size</code>.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RingBuffer.format">
<td><h3 id="RingBuffer.format" class="add-link hide-from-toc">2</h3></td>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#Format'>Format</a></code>
            </td>
            <td><p>Encoding of audio data in the buffer.
Required.</p>
</td>
        </tr>
        <tr id="RingBuffer.producer_bytes">
<td><h3 id="RingBuffer.producer_bytes" class="add-link hide-from-toc">3</h3></td>
            <td><code>producer_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of bytes allocated to the producer.</p>
<p>For PCM encodings, <code>P = producer_bytes / BytesPerFrame(format)</code>, where P
must be integral.</p>
<p>For non-PCM encodings, there are no constraints, however individual encodings
may impose stricter requirements.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RingBuffer.consumer_bytes">
<td><h3 id="RingBuffer.consumer_bytes" class="add-link hide-from-toc">4</h3></td>
            <td><code>consumer_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of bytes allocated to the consumer.</p>
<p>For PCM encodings, <code>C = consumer_bytes / BytesPerFrame(format)</code>, where C
must be integral.</p>
<p>For non-PCM encodings, there are no constraints, however individual encodings
may impose stricter requirements.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RingBuffer.reference_clock">
<td><h3 id="RingBuffer.reference_clock" class="add-link hide-from-toc">5</h3></td>
            <td><code>reference_clock</code></td>
            <td>
                <code>handle&lt;clock&gt;</code>
            </td>
            <td><p>Reference clock for the ring buffer.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="RingBuffer.reference_clock_domain">
<td><h3 id="RingBuffer.reference_clock_domain" class="add-link hide-from-toc">6</h3></td>
            <td><code>reference_clock_domain</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Domain of <code>reference_clock</code>. See <code>fuchsia.hardware.audio.ClockDomain</code>.
TODO(https://fxbug.dev/42066209): If fuchsia.hardware.audio doesn't need to import
fuchsia.audio, we can use that type directly below.</p>
<p>Optional. If not specified, defaults to <code>CLOCK_DOMAIN_EXTERNAL</code>.</p>
</td>
        </tr>
</table>

### StreamSinkOnWillCloseRequest  {#StreamSinkOnWillCloseRequest data-text="StreamSinkOnWillCloseRequest"}


*Defined in [fuchsia.audio/stream_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/stream_sink.fidl;l=51)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StreamSinkOnWillCloseRequest.reason">
<td><h3 id="StreamSinkOnWillCloseRequest.reason" class="add-link hide-from-toc">1</h3></td>
            <td><code>reason</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media2/'>fuchsia.media2</a>/<a class='link' href='../fuchsia.media2/#ConsumerClosedReason'>ConsumerClosedReason</a></code>
            </td>
            <td><p>Reason the connection will close.</p>
</td>
        </tr>
</table>

### StreamSinkPutPacketRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StreamSinkPutPacketRequest data-text="StreamSinkPutPacketRequest"}


*Defined in [fuchsia.audio/stream_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/stream_sink.fidl;l=14)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StreamSinkPutPacketRequest.packet">
<td><h3 id="StreamSinkPutPacketRequest.packet" class="add-link hide-from-toc">1</h3></td>
            <td><code>packet</code></td>
            <td>
                <code><a class='link' href='#Packet'>Packet</a></code>
            </td>
            <td><p>Describes the packet. This field is required.</p>
</td>
        </tr>
        <tr id="StreamSinkPutPacketRequest.release_fence">
<td><h3 id="StreamSinkPutPacketRequest.release_fence" class="add-link hide-from-toc">2</h3></td>
            <td><code>release_fence</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>Eventpair closed when the consumer is done with the packet and the buffer region
associated with the packet may be reused. Packets may be released in any order. The
release fence may be duplicated by the service, so it must be sent with right
<code>ZX_RIGHT_DUPLICATE</code>. This field is optional.</p>
</td>
        </tr>
</table>

### StreamSinkStartSegmentRequest  {#StreamSinkStartSegmentRequest data-text="StreamSinkStartSegmentRequest"}


*Defined in [fuchsia.audio/stream_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/stream_sink.fidl;l=27)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StreamSinkStartSegmentRequest.segment_id">
<td><h3 id="StreamSinkStartSegmentRequest.segment_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>segment_id</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Identifies the segment. New segment IDs for a given connection must always be strictly
increasing. This field is required.</p>
</td>
        </tr>
</table>

### StreamSinkWillCloseRequest  {#StreamSinkWillCloseRequest data-text="StreamSinkWillCloseRequest"}


*Defined in [fuchsia.audio/stream_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/stream_sink.fidl;l=43)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StreamSinkWillCloseRequest.reason">
<td><h3 id="StreamSinkWillCloseRequest.reason" class="add-link hide-from-toc">1</h3></td>
            <td><code>reason</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media2/'>fuchsia.media2</a>/<a class='link' href='../fuchsia.media2/#ProducerClosedReason'>ProducerClosedReason</a></code>
            </td>
            <td><p>Reason the connection will close.</p>
</td>
        </tr>
</table>


## **UNIONS**

### ChannelLayout [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ChannelLayout data-text="ChannelLayout"}
*Defined in [fuchsia.audio/format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/format.fidl;l=33)*
<p>Expresses the intended assignment of channels in an audio elementary stream.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelLayout.config">
<td><h3 id="ChannelLayout.config" class="add-link hide-from-toc">1</h3></td>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#ChannelConfig'>ChannelConfig</a></code>
            </td>
            <td><p>This value describes the assignment of every channel. Channel
configuration must agree with <code>channel_count</code>.</p>
</td>
        </tr>
</table>

### GainControl_SetGain_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GainControl_SetGain_Result data-text="GainControl_SetGain_Result"}
*Defined in [fuchsia.audio/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/gain.fidl;l=50)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GainControl_SetGain_Result.response">
<td><h3 id="GainControl_SetGain_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GainControl_SetGain_Response'>GainControl_SetGain_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GainControl_SetGain_Result.err">
<td><h3 id="GainControl_SetGain_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GainError'>GainError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### GainControl_SetMute_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GainControl_SetMute_Result data-text="GainControl_SetMute_Result"}
*Defined in [fuchsia.audio/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/gain.fidl;l=62)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GainControl_SetMute_Result.response">
<td><h3 id="GainControl_SetMute_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GainControl_SetMute_Response'>GainControl_SetMute_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GainControl_SetMute_Result.err">
<td><h3 id="GainControl_SetMute_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GainError'>GainError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### GainUpdateMethod [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GainUpdateMethod data-text="GainUpdateMethod"}
*Defined in [fuchsia.audio/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/gain.fidl;l=77)*
<p>Supported types of gain updates.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GainUpdateMethod.gain_db">
<td><h3 id="GainUpdateMethod.gain_db" class="add-link hide-from-toc">1</h3></td>
            <td><code>gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Immediately set the gain to this value.</p>
</td>
        </tr>
        <tr id="GainUpdateMethod.ramped">
<td><h3 id="GainUpdateMethod.ramped" class="add-link hide-from-toc">2</h3></td>
            <td><code>ramped</code></td>
            <td>
                <code><a class='link' href='#RampedGain'>RampedGain</a></code>
            </td>
            <td><p>Change the gain gradually using a ramp.</p>
</td>
        </tr>
</table>

### RampFunction [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RampFunction data-text="RampFunction"}
*Defined in [fuchsia.audio/gain.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/gain.fidl;l=95)*
<p>Supported types of ramping functions.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RampFunction.linear_slope">
<td><h3 id="RampFunction.linear_slope" class="add-link hide-from-toc">1</h3></td>
            <td><code>linear_slope</code></td>
            <td>
                <code><a class='link' href='#RampFunctionLinearSlope'>RampFunctionLinearSlope</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Timestamp [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Timestamp data-text="Timestamp"}
*Defined in [fuchsia.audio/stream_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/stream_sink.fidl;l=89)*
<p>Indicates the position of an audio packet in the stream timeline.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Timestamp.specified">
<td><h3 id="Timestamp.specified" class="add-link hide-from-toc">1</h3></td>
            <td><code>specified</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Specific time in the stream timeline. Units vary and are provided when the connection
is established.</p>
</td>
        </tr>
        <tr id="Timestamp.unspecified_continuous">
<td><h3 id="Timestamp.unspecified_continuous" class="add-link hide-from-toc">2</h3></td>
            <td><code>unspecified_continuous</code></td>
            <td>
                <code><a class='link' href='#UnspecifiedContinuous'>UnspecifiedContinuous</a></code>
            </td>
            <td><p>Indicates the packet should be presented immediately after the previous packet, if there is
a previous packet. If there is no previous packet, this option is equivalent to a
<code>specified</code> value of 0.</p>
<p>This option implies that the stream timeline should not ‘slip’ even if the packet
arrives late. The packet is intended to be presented immediately after the previous packet,
and the resulting timing is to be maintained regardless of the arrival time of the packet.</p>
</td>
        </tr>
        <tr id="Timestamp.unspecified_best_effort">
<td><h3 id="Timestamp.unspecified_best_effort" class="add-link hide-from-toc">3</h3></td>
            <td><code>unspecified_best_effort</code></td>
            <td>
                <code><a class='link' href='#UnspecifiedBestEffort'>UnspecifiedBestEffort</a></code>
            </td>
            <td><p>Indicates the packet should be presented as soon as possible after the previous packet, if
there is one, as soon as possible if not.</p>
<p>This option implies that the stream time should ‘slip’ if the packet arrives too late
to be rendered immediately after the previous packet. This option is often used when a gap
occurs in an un-timestamped stream, perhaps due to a lossy upstream source.</p>
</td>
        </tr>
</table>


## **BITS**

### PacketFlags [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PacketFlags data-text="PacketFlags"}
Type: <code>uint32</code>

*Defined in [fuchsia.audio/stream_sink.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/stream_sink.fidl;l=113)*
<p>Flags describing a packet.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PacketFlags.DROP_AFTER_DECODE">
<td><h3 id="PacketFlags.DROP_AFTER_DECODE" class="add-link hide-from-toc">DROP_AFTER_DECODE</h3></td>
            <td>1</td>
            <td><p>Indicates that this packet is provided only so that later packets can be interpreted. A
decoder should drop the decompressed packets generated from this packet.</p>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_COMPRESSION_PARAMETERS_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.audio/compression.fidl;l=7">MAX_COMPRESSION_PARAMETERS_SIZE</a></td>
                <td>
                    <code>32768</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum size of <code>Compression.parameters</code>.</p>
</td>
        </tr>
</table>
