[TOC]

# fuchsia.ultrasound


## **PROTOCOLS**

## Factory {#Factory}
*Defined in [fuchsia.ultrasound/factory.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ultrasound/factory.fidl#10)*


### CreateCapturer {#CreateCapturer}

<p>Creates a new <code>fuchsia.media.AudioCapturer</code> that is capable of capturing audio in
the ultrasonic frequency range.</p>
<p>See <code>fuchsia.media.AudioCore</code> for more information on the operation of a
<code>fuchsia.media.AudioCapturer</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioCapturer'>AudioCapturer</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reference_clock</code></td>
            <td>
                <code>handle&lt;clock&gt;</code>
            </td>
        </tr><tr>
            <td><code>stream_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioStreamType'>AudioStreamType</a></code>
            </td>
        </tr></table>

### CreateRenderer {#CreateRenderer}

<p>Creates a new <code>fuchsia.media.AudioRenderer</code> that is capable of producing audio in
the ultrasonic frequency range.</p>
<p>See <code>fuchsia.media.AudioCore</code> for more information on the operation of a
<code>fuchsia.media.AudioRenderer</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>renderer</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioRenderer'>AudioRenderer</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reference_clock</code></td>
            <td>
                <code>handle&lt;clock&gt;</code>
            </td>
        </tr><tr>
            <td><code>stream_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioStreamType'>AudioStreamType</a></code>
            </td>
        </tr></table>



## **STRUCTS**













