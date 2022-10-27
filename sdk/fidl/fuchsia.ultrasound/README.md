<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ultrasound

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Factory {#Factory}
*Defined in [fuchsia.ultrasound/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ultrasound/factory.fidl;l=11)*


### CreateCapturer {#Factory.CreateCapturer}

<p>Creates a new <code>fuchsia.media.AudioCapturer</code> that is capable of capturing audio in
the ultrasonic frequency range.</p>
<p>The capturer will be suitible for capturing audio at ultrasound frequencies. The
channelization and sample rate of the capturer will be fixed to whatever the underlying
device is configured for. The <code>fuchsia.media.AudioSampleFormat</code> will be <code>FLOAT</code>.</p>
<p>See <code>fuchsia.media.AudioCore</code> for more information on the operation of a
<code>fuchsia.media.AudioCapturer</code>, with the following differences:</p>
<ul>
<li>
<p><code>SetUsage</code> is disallowed. Ultrasound capturers do not have an associated
<code>fuchsia.media.AudioCaptureUsage</code>.</p>
</li>
<li>
<p><code>BindGainControl</code> is disallowed. Ultrasound capturers will always have unity gain.</p>
</li>
<li>
<p><code>SetPcmStreamType</code> is disallowed. The stream type of an ultrasound capturer is not
configurable, but instead returned from <code>CreateCapturer</code>.</p>
</li>
<li>
<p><code>SetReferenceClock</code> is disallowed. The reference clock of an ultrasound capturer is not
configurable, but instead returned from <code>CreateCapturer</code>.</p>
</li>
</ul>



#### Request {#Factory.CreateCapturer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioCapturer'>AudioCapturer</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Factory.CreateCapturer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>reference_clock</code></td>
            <td>
                <code>handle&lt;clock&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>stream_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioStreamType'>AudioStreamType</a></code>
            </td>
        </tr>
</table>

### CreateRenderer {#Factory.CreateRenderer}

<p>Creates a new <code>fuchsia.media.AudioRenderer</code> that is capable of producing audio in
the ultrasonic frequency range.</p>
<p>The renderer will be suitible for producing audio at ultrasound frequencies. The
channelization and sample rate of the renderer will be fixed to whatever the underlying
device is configured for. The <code>fuchsia.media.AudioSampleFormat</code> will be <code>FLOAT</code>.</p>
<p>See <code>fuchsia.media.AudioCore</code> for more information on the operation of a
<code>fuchsia.media.AudioRenderer</code>, with the following differences:</p>
<ul>
<li>
<p><code>SetUsage</code> is disallowed. Ultrasound renderers do not have an associated
<code>fuchsia.media.AudioRenderUsage</code>.</p>
</li>
<li>
<p><code>BindGainControl</code> is disallowed. Ultrasound renderers will always have unity gain.</p>
</li>
<li>
<p><code>SetPcmStreamType</code> is disallowed. The stream type of an ultrasound renderer is not
configurable, but instead returned from <code>CreateRenderer</code>.</p>
</li>
<li>
<p><code>SetReferenceClock</code> is disallowed. The reference clock of an ultrasound renderer is not
configurable, but instead returned from <code>CreateRenderer</code>.</p>
</li>
</ul>



#### Request {#Factory.CreateRenderer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>renderer</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioRenderer'>AudioRenderer</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Factory.CreateRenderer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>reference_clock</code></td>
            <td>
                <code>handle&lt;clock&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>stream_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioStreamType'>AudioStreamType</a></code>
            </td>
        </tr>
</table>







