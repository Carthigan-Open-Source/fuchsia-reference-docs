[TOC]

# fuchsia.hardware.buttons


## **PROTOCOLS**

## Buttons {#Buttons}
*Defined in [fuchsia.hardware.buttons/buttons.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.buttons/buttons.banjo;l=10)*


### GetChannel {#fuchsia.hardware.buttons/Buttons.GetChannel}

<p>Gets a channel for FIDL protocol.
|chan| : Channel for FIDL protocol.
@Returns: |status| : ZX_OK if succeeds.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>chan</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













