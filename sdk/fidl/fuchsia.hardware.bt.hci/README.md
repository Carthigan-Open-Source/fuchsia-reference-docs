[TOC]

# fuchsia.hardware.bt.hci


## **PROTOCOLS**

## BtHci {#BtHci}
*Defined in [fuchsia.hardware.bt.hci/bt-hci.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.bt.hci/bt-hci.banjo;l=10)*


### OpenAclDataChannel {#fuchsia.hardware.bt.hci/BtHci.OpenAclDataChannel}

<p>Open the two-way HCI ACL data channel.
Returns ZX_ERR_ALREADY_BOUND if the channel is already open.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OpenCommandChannel {#fuchsia.hardware.bt.hci/BtHci.OpenCommandChannel}

<p>Open the two-way HCI command channel for sending HCI commands and
receiving event packets.  Returns ZX_ERR_ALREADY_BOUND if the channel
is already open.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OpenSnoopChannel {#fuchsia.hardware.bt.hci/BtHci.OpenSnoopChannel}

<p>Open an output-only channel for monitoring HCI traffic.
The format of each message is: [1-octet flags] [n-octet payload]
The flags octet is a bitfield with the following values defined:</p>
<ul>
<li>0x00: The payload represents a command packet sent from the host to the
controller.</li>
<li>0x01: The payload represents an event packet sent by the controller.
Returns ZX_ERR_ALREADY_BOUND if the channel is already open.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













