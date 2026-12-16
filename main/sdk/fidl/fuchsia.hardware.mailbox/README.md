<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.mailbox

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Channel {#Channel}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=54)*
<p><code>Channel</code> represents a single mailbox channel that can be used to send messages to a
destination core.</p>


### RegisterListener {#Channel.RegisterListener}

<p>Registers a listener for incoming messages on this channel. Multiple listeners may NOT be
registered at a time. If a listener is already registered, this call will fail with
<code>ZX_ERR_ALREADY_BOUND</code>.</p>
<p>To unregister a listener, the server will close its end of the channel. Another listener
may be registered after the previous listener has been unregistered.</p>



#### Request {#Channel.RegisterListener_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code>client_end:<a class='link' href='#Listener'>Listener</a></code>
            </td>
        </tr>
</table>


#### Response {#Channel.RegisterListener_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_RegisterListener_Result'>Channel_RegisterListener_Result</a></code>
            </td>
        </tr>
</table>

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

### SendRequest {#Channel.SendRequest}

<p>Writes the request to the mailbox, interrupts the destination core, and
waits for the destination core to send a response.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>request</code> is larger than what the hardware can support.
Returns <code>ZX_ERR_NOT_SUPPORTED</code> if the destination core does not support correlating
requests to responses.</p>



#### Request {#Channel.SendRequest_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Channel.SendRequest_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_SendRequest_Result'>Channel_SendRequest_Result</a></code>
            </td>
        </tr>
</table>

## Listener {#Listener}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=12)*
<p><code>Listener</code> is used to receive messages from a mailbox channel.</p>
<p>The server end of this is held by the mailbox client.</p>


### OnMessage {#Listener.OnMessage}

<p>Called when a message is received on the mailbox channel.</p>
<p>The mailbox driver will not call <code>OnMessage</code> concurrently. It will wait
for the previous call to complete before sending another message.</p>
<p>If the client fails to respond to <code>OnMessage</code> in a timely manner, the
mailbox driver may run out of memory and drop subsequent messages.</p>
<p><code>lease</code> is an optional wake lease baton passed by the mailbox driver when
the message caused or arrived during a wake event, keeping the system
awake until the listener has handled the message (or acquired its own
wake lease).</p>



#### Request {#Listener.OnMessage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>message</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>lease</code></td>
            <td>
                <code>handle&lt;eventpair&gt;?</code>
            </td>
        </tr>
</table>


#### Response {#Listener.OnMessage_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Listener_OnMessage_Result'>Listener_OnMessage_Result</a></code>
            </td>
        </tr>
</table>

### OnRequest {#Listener.OnRequest}

<p>Called when a request is received on the mailbox channel.</p>
<p>The client should process the request and return the response payload based
on what was requested. The response will be returned to the remote core by
the mailbox driver.</p>
<p>If the listener returns an error, the error is logged by the mailbox driver
and no response is returned to the remote core.</p>
<p>The same concurrency rules as <code>OnMessage</code> apply.</p>
<p><code>lease</code> is an optional wake lease baton with the same semantics as in
<code>OnMessage</code>.</p>



#### Request {#Listener.OnRequest_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>message</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>lease</code></td>
            <td>
                <code>handle&lt;eventpair&gt;?</code>
            </td>
        </tr>
</table>


#### Response {#Listener.OnRequest_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Listener_OnRequest_Result'>Listener_OnRequest_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Channel_RegisterListener_Response  {#Channel_RegisterListener_Response data-text="Channel_RegisterListener_Response"}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=83)*

&lt;EMPTY&gt;

### Channel_SendMessage_Response  {#Channel_SendMessage_Response data-text="Channel_SendMessage_Response"}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=61)*

&lt;EMPTY&gt;

### Channel_SendRequest_Response  {#Channel_SendRequest_Response data-text="Channel_SendRequest_Response"}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=71)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Channel_SendRequest_Response.response">
            <td><code>response</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Listener_OnMessage_Response  {#Listener_OnMessage_Response data-text="Listener_OnMessage_Response"}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=28)*

&lt;EMPTY&gt;

### Listener_OnRequest_Response  {#Listener_OnRequest_Response data-text="Listener_OnRequest_Response"}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=46)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Listener_OnRequest_Response.response">
            <td><code>response</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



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
        <tr id="ChannelInfo.client">
<td><h3 id="ChannelInfo.client" class="add-link hide-from-toc">2</h3></td>
            <td><code>client</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Client service ID, unique for this channel. Optional.</p>
</td>
        </tr>
        <tr id="ChannelInfo.id">
<td><h3 id="ChannelInfo.id" class="add-link hide-from-toc">3</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Globally unique ID across all mailbox channels. Required.</p>
</td>
        </tr>
</table>

### ControllerInfo  {#ControllerInfo data-text="ControllerInfo"}


*Defined in [fuchsia.hardware.mailbox/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/metadata.fidl;l=18)*
<p><code>ControllerInfo</code> is passed to mailbox controller drivers via metadata.</p>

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

### Channel_RegisterListener_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Channel_RegisterListener_Result data-text="Channel_RegisterListener_Result"}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=83)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Channel_RegisterListener_Result.response">
<td><h3 id="Channel_RegisterListener_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Channel_RegisterListener_Response'>Channel_RegisterListener_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_RegisterListener_Result.err">
<td><h3 id="Channel_RegisterListener_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_RegisterListener_Result.framework_err">
<td><h3 id="Channel_RegisterListener_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Channel_SendMessage_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Channel_SendMessage_Result data-text="Channel_SendMessage_Result"}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=61)*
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

### Channel_SendRequest_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Channel_SendRequest_Result data-text="Channel_SendRequest_Result"}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=71)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Channel_SendRequest_Result.response">
<td><h3 id="Channel_SendRequest_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Channel_SendRequest_Response'>Channel_SendRequest_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_SendRequest_Result.err">
<td><h3 id="Channel_SendRequest_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_SendRequest_Result.framework_err">
<td><h3 id="Channel_SendRequest_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Listener_OnMessage_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Listener_OnMessage_Result data-text="Listener_OnMessage_Result"}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=28)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Listener_OnMessage_Result.response">
<td><h3 id="Listener_OnMessage_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Listener_OnMessage_Response'>Listener_OnMessage_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Listener_OnMessage_Result.err">
<td><h3 id="Listener_OnMessage_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Listener_OnMessage_Result.framework_err">
<td><h3 id="Listener_OnMessage_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Listener_OnRequest_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Listener_OnRequest_Result data-text="Listener_OnRequest_Result"}
*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=46)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Listener_OnRequest_Result.response">
<td><h3 id="Listener_OnRequest_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Listener_OnRequest_Response'>Listener_OnRequest_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Listener_OnRequest_Result.err">
<td><h3 id="Listener_OnRequest_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Listener_OnRequest_Result.framework_err">
<td><h3 id="Listener_OnRequest_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.mailbox/mailbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=86)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="channel">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mailbox/mailbox.fidl;l=87">channel</a></td>
            <td>
                <code>fuchsia.hardware.mailbox/Channel</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
