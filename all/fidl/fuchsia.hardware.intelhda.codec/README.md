[TOC]

# fuchsia.hardware.intelhda.codec


## **PROTOCOLS**

## IhdaCodec {#IhdaCodec}
*Defined in [fuchsia.hardware.intelhda.codec/intel-hda-codec.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.intelhda.codec/intel-hda-codec.banjo;l=10)*


### GetDriverChannel {#fuchsia.hardware.intelhda.codec/IhdaCodec.GetDriverChannel}

<p>Fetch a zx_handle_t to a channel which can be used to communicate with the codec device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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













