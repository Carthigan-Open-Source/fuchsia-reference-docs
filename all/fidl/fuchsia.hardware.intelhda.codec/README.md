<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.intelhda.codec



## **PROTOCOLS**

## IhdaCodec {#IhdaCodec}
*Defined in [fuchsia.hardware.intelhda.codec/intel-hda-codec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.intelhda.codec/intel-hda-codec.fidl;l=10)*



### GetDriverChannel {#IhdaCodec.GetDriverChannel}

<p>Fetch a zx_handle_t to a channel which can be used to communicate with the codec device.</p>


#### Request {#IhdaCodec.GetDriverChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#IhdaCodec.GetDriverChannel_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**













