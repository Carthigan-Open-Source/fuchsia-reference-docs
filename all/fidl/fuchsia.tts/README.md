<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.tts



## **PROTOCOLS**

## TtsService {#TtsService}
*Defined in [fuchsia.tts/tts.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tts/tts.fidl;l=7)*



### Say {#TtsService.Say}

<p>Speak the string of words provided.  Return the provided token to the
caller when the speaking has finished.</p>


#### Request {#TtsService.Say_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>words</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>token</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#TtsService.Say_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



## **STRUCTS**













