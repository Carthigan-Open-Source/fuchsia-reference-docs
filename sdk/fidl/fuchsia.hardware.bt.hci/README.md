<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.bt.hci



## **PROTOCOLS**

## BtHci {#BtHci}
*Defined in [fuchsia.hardware.bt.hci/bt-hci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.hci/bt-hci.fidl;l=10)*



### OpenAclDataChannel {#BtHci.OpenAclDataChannel}

<p>Open the two-way HCI ACL data channel.
Returns ZX_ERR_ALREADY_BOUND if the channel is already open.</p>


#### Request {#BtHci.OpenAclDataChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#BtHci.OpenAclDataChannel_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OpenCommandChannel {#BtHci.OpenCommandChannel}

<p>Open the two-way HCI command channel for sending HCI commands and
receiving event packets.  Returns ZX_ERR_ALREADY_BOUND if the channel
is already open.</p>


#### Request {#BtHci.OpenCommandChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#BtHci.OpenCommandChannel_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OpenSnoopChannel {#BtHci.OpenSnoopChannel}

<p>Open an output-only channel for monitoring HCI traffic.
The format of each message is: [1-octet flags] [n-octet payload]
The flags octet is a bitfield with the following values defined:</p>
<ul>
<li>0x00: The payload represents a command packet sent from the host to the
controller.</li>
<li>0x01: The payload represents an event packet sent by the controller.
Returns ZX_ERR_ALREADY_BOUND if the channel is already open.</li>
</ul>


#### Request {#BtHci.OpenSnoopChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#BtHci.OpenSnoopChannel_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













