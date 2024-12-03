<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.mailbox

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Channel {#Channel}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=12)*
<p><code>Channel</code> represents a single mailbox channel that can be used to send messages to a
destination core.</p>


### SendMessage {#Channel.SendMessage}

<p>Writes the message to the mailbox, interrupts the destination core, and (if applicable)
waits for the destination core to ack the message.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>message</code> is larger than what the hardware can support.</p>



#### Request {#Channel.SendMessage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>message</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Channel.SendMessage_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_SendMessage_Result'>Channel_SendMessage_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Channel_SendMessage_Response  {#Channel_SendMessage_Response data-text="Channel_SendMessage_Response"}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=19)*

&lt;EMPTY&gt;



## **TABLES**

### ChannelInfo  {#ChannelInfo data-text="ChannelInfo"}


*Defined in [fuchsia.hardware.mailbox/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/metadata.fidl;l=7)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelInfo.channel">
<td><h3 id="ChannelInfo.channel" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Channel number, unique for this controller. Required.</p>
</td>
        </tr>
</table>

### ControllerInfo  {#ControllerInfo data-text="ControllerInfo"}


*Defined in [fuchsia.hardware.mailbox/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/metadata.fidl;l=14)*
<p>'MBOX'</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControllerInfo.id">
<td><h3 id="ControllerInfo.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Board-specific controller ID. Optional.</p>
</td>
        </tr>
        <tr id="ControllerInfo.channels">
<td><h3 id="ControllerInfo.channels" class="add-link hide-from-toc">2</h3></td>
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ChannelInfo'>ChannelInfo</a>&gt;</code>
            </td>
            <td><p>Mailbox channels. Optional.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Channel_SendMessage_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Channel_SendMessage_Result data-text="Channel_SendMessage_Result"}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=19)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Channel_SendMessage_Result.response">
<td><h3 id="Channel_SendMessage_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Channel_SendMessage_Response'>Channel_SendMessage_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_SendMessage_Result.err">
<td><h3 id="Channel_SendMessage_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="CONTROLLER_INFO_METADATA_TYPE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/metadata.fidl;l=13">CONTROLLER_INFO_METADATA_TYPE</a></td>
                <td>
                    <code>1481589325</code>
                </td>
                <td><code>uint32</code></td>
            <td><p><code>ControllerInfo</code> is passed to mailbox controller drivers via metadata.</p>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=22)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="channel">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=23">channel</a></td>
            <td>
                <code>fuchsia.hardware.mailbox/Channel</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
