<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.fdomain

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>


## **PROTOCOLS**

## Channel {#Channel}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=23)*
<p>FDomain operations on Channels.</p>


### CreateChannel {#Channel.CreateChannel}

<p>Create a new channel in this FDomain and return both its ends.</p>



#### Request {#Channel.CreateChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handles</code></td>
            <td>
                <code>array&lt;<a class='link' href='#NewHandleId'>NewHandleId</a>,&nbsp;2&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Channel.CreateChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_CreateChannel_Result'>Channel_CreateChannel_Result</a></code>
            </td>
        </tr>
</table>

### OnChannelStreamingData {#Channel.OnChannelStreamingData}

<p>Data read asynchronously from a channel.</p>




#### Response {#Channel.OnChannelStreamingData_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>channel_sent</code></td>
            <td>
                <code><a class='link' href='#ChannelSent'>ChannelSent</a></code>
            </td>
        </tr>
</table>

### ReadChannel {#Channel.ReadChannel}

<p>Read a message from a channel. This method will fail if the channel is currently being read
using the streaming read functions.</p>
<p>Note that this method is not like zx_channel_read in that it will not
return <code>SHOULD_WAIT</code> but will instead delay returning until there is data
to return.</p>



#### Request {#Channel.ReadChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#Channel.ReadChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_ReadChannel_Result'>Channel_ReadChannel_Result</a></code>
            </td>
        </tr>
</table>

### ReadChannelStreamingStart {#Channel.ReadChannelStreamingStart}

<p>Starts reading from the given channel. Data is returned via the <code>ChannelStreamingData</code> event.
That event will occur repeatedly until <code>ReadChannelStreamingStop</code> is called for the same handle
or the event indicates the handle is closed.</p>



#### Request {#Channel.ReadChannelStreamingStart_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#Channel.ReadChannelStreamingStart_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_ReadChannelStreamingStart_Result'>Channel_ReadChannelStreamingStart_Result</a></code>
            </td>
        </tr>
</table>

### ReadChannelStreamingStop {#Channel.ReadChannelStreamingStop}

<p>Stop asynchronous reading from the given channel.</p>



#### Request {#Channel.ReadChannelStreamingStop_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#Channel.ReadChannelStreamingStop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_ReadChannelStreamingStop_Result'>Channel_ReadChannelStreamingStop_Result</a></code>
            </td>
        </tr>
</table>

### WriteChannel {#Channel.WriteChannel}

<p>Write to a channel. Handles are always consumed.</p>



#### Request {#Channel.WriteChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:65536</code>
            </td>
        </tr>
        <tr>
            <td><code>handles</code></td>
            <td>
                <code><a class='link' href='#Handles'>Handles</a></code>
            </td>
        </tr>
</table>


#### Response {#Channel.WriteChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_WriteChannel_Result'>Channel_WriteChannel_Result</a></code>
            </td>
        </tr>
</table>

## Event {#Event}
*Defined in [fuchsia.fdomain/event.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/event.fidl;l=8)*
<p>FDomain operations on Events.</p>


### CreateEvent {#Event.CreateEvent}

<p>Create a new event in this FDomain and return it.</p>



#### Request {#Event.CreateEvent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#NewHandleId'>NewHandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#Event.CreateEvent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Event_CreateEvent_Result'>Event_CreateEvent_Result</a></code>
            </td>
        </tr>
</table>

## EventPair {#EventPair}
*Defined in [fuchsia.fdomain/event_pair.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/event_pair.fidl;l=8)*
<p>FDomain operations on EventPairs.</p>


### CreateEventPair {#EventPair.CreateEventPair}

<p>Create a new event pair in this FDomain and return both its ends.</p>



#### Request {#EventPair.CreateEventPair_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handles</code></td>
            <td>
                <code>array&lt;<a class='link' href='#NewHandleId'>NewHandleId</a>,&nbsp;2&gt;</code>
            </td>
        </tr>
</table>


#### Response {#EventPair.CreateEventPair_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#EventPair_CreateEventPair_Result'>EventPair_CreateEventPair_Result</a></code>
            </td>
        </tr>
</table>

## FDomain {#FDomain}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=129)*
<p>The FDomain control protocol.</p>
<p>This protocol is designed to be used over a network or other non-channel
transport.</p>


### Close {#FDomain.Close}

<p>Close one or more handles.</p>



#### Request {#FDomain.Close_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleId'>HandleId</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#FDomain.Close_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#FDomain_Close_Result'>FDomain_Close_Result</a></code>
            </td>
        </tr>
</table>

### CreateChannel {#FDomain.CreateChannel}

<p>Create a new channel in this FDomain and return both its ends.</p>



#### Request {#FDomain.CreateChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handles</code></td>
            <td>
                <code>array&lt;<a class='link' href='#NewHandleId'>NewHandleId</a>,&nbsp;2&gt;</code>
            </td>
        </tr>
</table>


#### Response {#FDomain.CreateChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_CreateChannel_Result'>Channel_CreateChannel_Result</a></code>
            </td>
        </tr>
</table>

### CreateEvent {#FDomain.CreateEvent}

<p>Create a new event in this FDomain and return it.</p>



#### Request {#FDomain.CreateEvent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#NewHandleId'>NewHandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.CreateEvent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Event_CreateEvent_Result'>Event_CreateEvent_Result</a></code>
            </td>
        </tr>
</table>

### CreateEventPair {#FDomain.CreateEventPair}

<p>Create a new event pair in this FDomain and return both its ends.</p>



#### Request {#FDomain.CreateEventPair_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handles</code></td>
            <td>
                <code>array&lt;<a class='link' href='#NewHandleId'>NewHandleId</a>,&nbsp;2&gt;</code>
            </td>
        </tr>
</table>


#### Response {#FDomain.CreateEventPair_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#EventPair_CreateEventPair_Result'>EventPair_CreateEventPair_Result</a></code>
            </td>
        </tr>
</table>

### CreateSocket {#FDomain.CreateSocket}

<p>Create a new socket in this FDomain and return both its ends.</p>



#### Request {#FDomain.CreateSocket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#SocketType'>SocketType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>handles</code></td>
            <td>
                <code>array&lt;<a class='link' href='#NewHandleId'>NewHandleId</a>,&nbsp;2&gt;</code>
            </td>
        </tr>
</table>


#### Response {#FDomain.CreateSocket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_CreateSocket_Result'>Socket_CreateSocket_Result</a></code>
            </td>
        </tr>
</table>

### CreateVmo {#FDomain.CreateVmo}

<p>Create a new VMO in this FDomain.</p>



#### Request {#FDomain.CreateVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#VmoOptions'>VmoOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#NewHandleId'>NewHandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.CreateVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_CreateVmo_Result'>Vmo_CreateVmo_Result</a></code>
            </td>
        </tr>
</table>

### Duplicate {#FDomain.Duplicate}

<p>Duplicate a handle.</p>



#### Request {#FDomain.Duplicate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>new_handle</code></td>
            <td>
                <code><a class='link' href='#NewHandleId'>NewHandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Rights'>Rights</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.Duplicate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#FDomain_Duplicate_Result'>FDomain_Duplicate_Result</a></code>
            </td>
        </tr>
</table>

### GetKoid {#FDomain.GetKoid}

<p>Return the kernel object ID (koid) of the handle.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 30</span></div>



#### Request {#FDomain.GetKoid_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.GetKoid_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#FDomain_GetKoid_Result'>FDomain_GetKoid_Result</a></code>
            </td>
        </tr>
</table>

### GetNamespace {#FDomain.GetNamespace}

<p>Adds a new channel handle to this namespace which points to a
fuchsia.io.Directory. Can be used to "bootstrap" the FDomain.</p>



#### Request {#FDomain.GetNamespace_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>new_handle</code></td>
            <td>
                <code><a class='link' href='#NewHandleId'>NewHandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.GetNamespace_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#FDomain_GetNamespace_Result'>FDomain_GetNamespace_Result</a></code>
            </td>
        </tr>
</table>

### GetVmoSize {#FDomain.GetVmoSize}

<p>Get the size of a VMO in bytes.</p>



#### Request {#FDomain.GetVmoSize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.GetVmoSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_GetVmoSize_Result'>Vmo_GetVmoSize_Result</a></code>
            </td>
        </tr>
</table>

### GetVmoStreamSize {#FDomain.GetVmoStreamSize}

<p>Get the stream size of a VMO in bytes.</p>



#### Request {#FDomain.GetVmoStreamSize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.GetVmoStreamSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_GetVmoStreamSize_Result'>Vmo_GetVmoStreamSize_Result</a></code>
            </td>
        </tr>
</table>

### OnChannelStreamingData {#FDomain.OnChannelStreamingData}

<p>Data read asynchronously from a channel.</p>




#### Response {#FDomain.OnChannelStreamingData_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>channel_sent</code></td>
            <td>
                <code><a class='link' href='#ChannelSent'>ChannelSent</a></code>
            </td>
        </tr>
</table>

### OnSocketStreamingData {#FDomain.OnSocketStreamingData}

<p>Data read asynchronously from a socket.</p>




#### Response {#FDomain.OnSocketStreamingData_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>socket_message</code></td>
            <td>
                <code><a class='link' href='#SocketMessage'>SocketMessage</a></code>
            </td>
        </tr>
</table>

### ReadChannel {#FDomain.ReadChannel}

<p>Read a message from a channel. This method will fail if the channel is currently being read
using the streaming read functions.</p>
<p>Note that this method is not like zx_channel_read in that it will not
return <code>SHOULD_WAIT</code> but will instead delay returning until there is data
to return.</p>



#### Request {#FDomain.ReadChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.ReadChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_ReadChannel_Result'>Channel_ReadChannel_Result</a></code>
            </td>
        </tr>
</table>

### ReadChannelStreamingStart {#FDomain.ReadChannelStreamingStart}

<p>Starts reading from the given channel. Data is returned via the <code>ChannelStreamingData</code> event.
That event will occur repeatedly until <code>ReadChannelStreamingStop</code> is called for the same handle
or the event indicates the handle is closed.</p>



#### Request {#FDomain.ReadChannelStreamingStart_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.ReadChannelStreamingStart_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_ReadChannelStreamingStart_Result'>Channel_ReadChannelStreamingStart_Result</a></code>
            </td>
        </tr>
</table>

### ReadChannelStreamingStop {#FDomain.ReadChannelStreamingStop}

<p>Stop asynchronous reading from the given channel.</p>



#### Request {#FDomain.ReadChannelStreamingStop_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.ReadChannelStreamingStop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_ReadChannelStreamingStop_Result'>Channel_ReadChannelStreamingStop_Result</a></code>
            </td>
        </tr>
</table>

### ReadSocket {#FDomain.ReadSocket}

<p>Read data from a socket. This method will fail if the socket is currently being read
asynchronously.</p>



#### Request {#FDomain.ReadSocket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>max_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#FDomain.ReadSocket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_ReadSocket_Result'>Socket_ReadSocket_Result</a></code>
            </td>
        </tr>
</table>

### ReadSocketStreamingStart {#FDomain.ReadSocketStreamingStart}

<p>Starts reading from the given socket. Data is returned via the <code>SocketStreamingData</code> event. That
event will occur repeatedly until <code>ReadSocketStreamingStop</code> is called for the same handle or the
event indicates the handle is closed.</p>



#### Request {#FDomain.ReadSocketStreamingStart_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.ReadSocketStreamingStart_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_ReadSocketStreamingStart_Result'>Socket_ReadSocketStreamingStart_Result</a></code>
            </td>
        </tr>
</table>

### ReadSocketStreamingStop {#FDomain.ReadSocketStreamingStop}

<p>Stop asynchronous reading from the given socket.</p>



#### Request {#FDomain.ReadSocketStreamingStop_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.ReadSocketStreamingStop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_ReadSocketStreamingStop_Result'>Socket_ReadSocketStreamingStop_Result</a></code>
            </td>
        </tr>
</table>

### ReadVmo {#FDomain.ReadVmo}

<p>Read data from a VMO.</p>



#### Request {#FDomain.ReadVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#FDomain.ReadVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_ReadVmo_Result'>Vmo_ReadVmo_Result</a></code>
            </td>
        </tr>
</table>

### Replace {#FDomain.Replace}

<p>Close a handle and replace it with a new one with possibly different
rights.</p>



#### Request {#FDomain.Replace_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>new_handle</code></td>
            <td>
                <code><a class='link' href='#NewHandleId'>NewHandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Rights'>Rights</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.Replace_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#FDomain_Replace_Result'>FDomain_Replace_Result</a></code>
            </td>
        </tr>
</table>

### SetSocketDisposition {#FDomain.SetSocketDisposition}

<p>Set the disposition of a given socket.</p>



#### Request {#FDomain.SetSocketDisposition_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>disposition</code></td>
            <td>
                <code><a class='link' href='#SocketDisposition'>SocketDisposition</a></code>
            </td>
        </tr>
        <tr>
            <td><code>disposition_peer</code></td>
            <td>
                <code><a class='link' href='#SocketDisposition'>SocketDisposition</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.SetSocketDisposition_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_SetSocketDisposition_Result'>Socket_SetSocketDisposition_Result</a></code>
            </td>
        </tr>
</table>

### SetVmoSize {#FDomain.SetVmoSize}

<p>Set the size of a VMO in bytes.</p>



#### Request {#FDomain.SetVmoSize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#FDomain.SetVmoSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_SetVmoSize_Result'>Vmo_SetVmoSize_Result</a></code>
            </td>
        </tr>
</table>

### SetVmoStreamSize {#FDomain.SetVmoStreamSize}

<p>Set the stream size of a VMO in bytes.</p>



#### Request {#FDomain.SetVmoStreamSize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#FDomain.SetVmoStreamSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_SetVmoStreamSize_Result'>Vmo_SetVmoStreamSize_Result</a></code>
            </td>
        </tr>
</table>

### Signal {#FDomain.Signal}

<p>Set or clear signals on a handle.</p>



#### Request {#FDomain.Signal_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>set</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Signals'>Signals</a></code>
            </td>
        </tr>
        <tr>
            <td><code>clear</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Signals'>Signals</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.Signal_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#FDomain_Signal_Result'>FDomain_Signal_Result</a></code>
            </td>
        </tr>
</table>

### SignalPeer {#FDomain.SignalPeer}

<p>Set or clear signals on a handle's peer.</p>



#### Request {#FDomain.SignalPeer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>set</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Signals'>Signals</a></code>
            </td>
        </tr>
        <tr>
            <td><code>clear</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Signals'>Signals</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.SignalPeer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#FDomain_SignalPeer_Result'>FDomain_SignalPeer_Result</a></code>
            </td>
        </tr>
</table>

### WaitForSignals {#FDomain.WaitForSignals}

<p>Wait for signals from the given handle. Reply will be returned when one
of the given signals is asserted.</p>



#### Request {#FDomain.WaitForSignals_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>signals</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Signals'>Signals</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.WaitForSignals_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#FDomain_WaitForSignals_Result'>FDomain_WaitForSignals_Result</a></code>
            </td>
        </tr>
</table>

### WriteChannel {#FDomain.WriteChannel}

<p>Write to a channel. Handles are always consumed.</p>



#### Request {#FDomain.WriteChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:65536</code>
            </td>
        </tr>
        <tr>
            <td><code>handles</code></td>
            <td>
                <code><a class='link' href='#Handles'>Handles</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.WriteChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Channel_WriteChannel_Result'>Channel_WriteChannel_Result</a></code>
            </td>
        </tr>
</table>

### WriteSocket {#FDomain.WriteSocket}

<p>Write to a socket. This will attempt to write all the data passed, and
will block and retry whenever it is safe (e.g. it should never return
SHOULD_WAIT). The <code>WriteSocketError</code> contains a <code>wrote</code> parameter to
indicate if some bytes were written successfully before the failure
occurred.</p>



#### Request {#FDomain.WriteSocket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#FDomain.WriteSocket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_WriteSocket_Result'>Socket_WriteSocket_Result</a></code>
            </td>
        </tr>
</table>

### WriteVmo {#FDomain.WriteVmo}

<p>Write data to a VMO.</p>



#### Request {#FDomain.WriteVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#FDomain.WriteVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_WriteVmo_Result'>Vmo_WriteVmo_Result</a></code>
            </td>
        </tr>
</table>

## Socket {#Socket}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=33)*
<p>FDomain operations on sockets</p>


### CreateSocket {#Socket.CreateSocket}

<p>Create a new socket in this FDomain and return both its ends.</p>



#### Request {#Socket.CreateSocket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#SocketType'>SocketType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>handles</code></td>
            <td>
                <code>array&lt;<a class='link' href='#NewHandleId'>NewHandleId</a>,&nbsp;2&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Socket.CreateSocket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_CreateSocket_Result'>Socket_CreateSocket_Result</a></code>
            </td>
        </tr>
</table>

### OnSocketStreamingData {#Socket.OnSocketStreamingData}

<p>Data read asynchronously from a socket.</p>




#### Response {#Socket.OnSocketStreamingData_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>socket_message</code></td>
            <td>
                <code><a class='link' href='#SocketMessage'>SocketMessage</a></code>
            </td>
        </tr>
</table>

### ReadSocket {#Socket.ReadSocket}

<p>Read data from a socket. This method will fail if the socket is currently being read
asynchronously.</p>



#### Request {#Socket.ReadSocket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>max_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Socket.ReadSocket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_ReadSocket_Result'>Socket_ReadSocket_Result</a></code>
            </td>
        </tr>
</table>

### ReadSocketStreamingStart {#Socket.ReadSocketStreamingStart}

<p>Starts reading from the given socket. Data is returned via the <code>SocketStreamingData</code> event. That
event will occur repeatedly until <code>ReadSocketStreamingStop</code> is called for the same handle or the
event indicates the handle is closed.</p>



#### Request {#Socket.ReadSocketStreamingStart_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.ReadSocketStreamingStart_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_ReadSocketStreamingStart_Result'>Socket_ReadSocketStreamingStart_Result</a></code>
            </td>
        </tr>
</table>

### ReadSocketStreamingStop {#Socket.ReadSocketStreamingStop}

<p>Stop asynchronous reading from the given socket.</p>



#### Request {#Socket.ReadSocketStreamingStop_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.ReadSocketStreamingStop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_ReadSocketStreamingStop_Result'>Socket_ReadSocketStreamingStop_Result</a></code>
            </td>
        </tr>
</table>

### SetSocketDisposition {#Socket.SetSocketDisposition}

<p>Set the disposition of a given socket.</p>



#### Request {#Socket.SetSocketDisposition_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>disposition</code></td>
            <td>
                <code><a class='link' href='#SocketDisposition'>SocketDisposition</a></code>
            </td>
        </tr>
        <tr>
            <td><code>disposition_peer</code></td>
            <td>
                <code><a class='link' href='#SocketDisposition'>SocketDisposition</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetSocketDisposition_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_SetSocketDisposition_Result'>Socket_SetSocketDisposition_Result</a></code>
            </td>
        </tr>
</table>

### WriteSocket {#Socket.WriteSocket}

<p>Write to a socket. This will attempt to write all the data passed, and
will block and retry whenever it is safe (e.g. it should never return
SHOULD_WAIT). The <code>WriteSocketError</code> contains a <code>wrote</code> parameter to
indicate if some bytes were written successfully before the failure
occurred.</p>



#### Request {#Socket.WriteSocket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Socket.WriteSocket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_WriteSocket_Result'>Socket_WriteSocket_Result</a></code>
            </td>
        </tr>
</table>

## Vmo {#Vmo}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=17)*
<p>FDomain operations on VMOs (Virtual Memory Objects).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### CreateVmo {#Vmo.CreateVmo}

<p>Create a new VMO in this FDomain.</p>



#### Request {#Vmo.CreateVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#VmoOptions'>VmoOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#NewHandleId'>NewHandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#Vmo.CreateVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_CreateVmo_Result'>Vmo_CreateVmo_Result</a></code>
            </td>
        </tr>
</table>

### GetVmoSize {#Vmo.GetVmoSize}

<p>Get the size of a VMO in bytes.</p>



#### Request {#Vmo.GetVmoSize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#Vmo.GetVmoSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_GetVmoSize_Result'>Vmo_GetVmoSize_Result</a></code>
            </td>
        </tr>
</table>

### GetVmoStreamSize {#Vmo.GetVmoStreamSize}

<p>Get the stream size of a VMO in bytes.</p>



#### Request {#Vmo.GetVmoStreamSize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#Vmo.GetVmoStreamSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_GetVmoStreamSize_Result'>Vmo_GetVmoStreamSize_Result</a></code>
            </td>
        </tr>
</table>

### ReadVmo {#Vmo.ReadVmo}

<p>Read data from a VMO.</p>



#### Request {#Vmo.ReadVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Vmo.ReadVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_ReadVmo_Result'>Vmo_ReadVmo_Result</a></code>
            </td>
        </tr>
</table>

### SetVmoSize {#Vmo.SetVmoSize}

<p>Set the size of a VMO in bytes.</p>



#### Request {#Vmo.SetVmoSize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Vmo.SetVmoSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_SetVmoSize_Result'>Vmo_SetVmoSize_Result</a></code>
            </td>
        </tr>
</table>

### SetVmoStreamSize {#Vmo.SetVmoStreamSize}

<p>Set the stream size of a VMO in bytes.</p>



#### Request {#Vmo.SetVmoStreamSize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Vmo.SetVmoStreamSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_SetVmoStreamSize_Result'>Vmo_SetVmoStreamSize_Result</a></code>
            </td>
        </tr>
</table>

### WriteVmo {#Vmo.WriteVmo}

<p>Write data to a VMO.</p>



#### Request {#Vmo.WriteVmo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Vmo.WriteVmo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vmo_WriteVmo_Result'>Vmo_WriteVmo_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### AioStopped  {#AioStopped data-text="AioStopped"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=32)*
<p>A return value indicating asynchronous IO has stopped, optionally with an error.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="AioStopped.error">
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BadHandleId  {#BadHandleId data-text="BadHandleId"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=41)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BadHandleId.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ChannelMessage  {#ChannelMessage data-text="ChannelMessage"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=16)*
<p>Message received through a channel.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ChannelMessage.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;:65536</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ChannelMessage.handles">
            <td><code>handles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleInfo'>HandleInfo</a>&gt;:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Channel_CreateChannel_Response  {#Channel_CreateChannel_Response data-text="Channel_CreateChannel_Response"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=27)*

&lt;EMPTY&gt;

### Channel_ReadChannelStreamingStart_Response  {#Channel_ReadChannelStreamingStart_Response data-text="Channel_ReadChannelStreamingStart_Response"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=56)*

&lt;EMPTY&gt;

### Channel_ReadChannelStreamingStop_Response  {#Channel_ReadChannelStreamingStop_Response data-text="Channel_ReadChannelStreamingStop_Response"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=61)*

&lt;EMPTY&gt;

### Channel_WriteChannel_Response  {#Channel_WriteChannel_Response data-text="Channel_WriteChannel_Response"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=49)*

&lt;EMPTY&gt;

### ClosedDuringRead  {#ClosedDuringRead data-text="ClosedDuringRead"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=80)*

&lt;EMPTY&gt;

### EventPair_CreateEventPair_Response  {#EventPair_CreateEventPair_Response data-text="EventPair_CreateEventPair_Response"}
*Defined in [fuchsia.fdomain/event_pair.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/event_pair.fidl;l=12)*

&lt;EMPTY&gt;

### Event_CreateEvent_Response  {#Event_CreateEvent_Response data-text="Event_CreateEvent_Response"}
*Defined in [fuchsia.fdomain/event.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/event.fidl;l=12)*

&lt;EMPTY&gt;

### FDomain_Close_Response  {#FDomain_Close_Response data-text="FDomain_Close_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=146)*

&lt;EMPTY&gt;

### FDomain_Duplicate_Response  {#FDomain_Duplicate_Response data-text="FDomain_Duplicate_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=153)*

&lt;EMPTY&gt;

### FDomain_GetKoid_Response  {#FDomain_GetKoid_Response data-text="FDomain_GetKoid_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=190)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="FDomain_GetKoid_Response.koid">
            <td><code>koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FDomain_GetNamespace_Response  {#FDomain_GetNamespace_Response data-text="FDomain_GetNamespace_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=141)*

&lt;EMPTY&gt;

### FDomain_Replace_Response  {#FDomain_Replace_Response data-text="FDomain_Replace_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=161)*

&lt;EMPTY&gt;

### FDomain_SignalPeer_Response  {#FDomain_SignalPeer_Response data-text="FDomain_SignalPeer_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=175)*

&lt;EMPTY&gt;

### FDomain_Signal_Response  {#FDomain_Signal_Response data-text="FDomain_Signal_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=168)*

&lt;EMPTY&gt;

### FDomain_WaitForSignals_Response  {#FDomain_WaitForSignals_Response data-text="FDomain_WaitForSignals_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=182)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="FDomain_WaitForSignals_Response.signals">
            <td><code>signals</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Signals'>Signals</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleDisposition  {#HandleDisposition data-text="HandleDisposition"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=119)*
<p>A handle disposition. Contains a handle to be written to a channel, as well
as an operation to perform before writing.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HandleDisposition.handle">
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleOp'>HandleOp</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="HandleDisposition.rights">
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Rights'>Rights</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleId  {#HandleId data-text="HandleId"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=11)*
<p>A handle ID. This is the same size as an actual Zircon handle, and refers to
one conceptually, but internally it is not actually a Zircon handle number.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HandleId.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleInfo  {#HandleInfo data-text="HandleInfo"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=25)*
<p>A handle, and the rights that handle is known to possess. This is meant to be
a direct analogue to <code>zx_handle_info_t</code> as described in
https://fuchsia.dev/reference/syscalls/channel_read_etc</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HandleInfo.handle">
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="HandleInfo.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#ObjType'>ObjType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="HandleInfo.rights">
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Rights'>Rights</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NewHandleId  {#NewHandleId data-text="NewHandleId"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=18)*
<p>A new handle ID. The ID should be a handle ID that has not been used before
in this session. The call this is passed to will presumably make a handle at
this ID, and it can be used as a <code>HandleId</code> in subsequent calls.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NewHandleId.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NewHandleIdOutOfRange  {#NewHandleIdOutOfRange data-text="NewHandleIdOutOfRange"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=47)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NewHandleIdOutOfRange.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NewHandleIdReused  {#NewHandleIdReused data-text="NewHandleIdReused"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=52)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NewHandleIdReused.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="NewHandleIdReused.same_call">
            <td><code>same_call</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates this <code>NewHandleId</code> did not collide before the method was called,
but we passed the same <code>NewHandleId</code> to the method twice.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### NoReadInProgress  {#NoReadInProgress data-text="NoReadInProgress"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=73)*

&lt;EMPTY&gt;

### RightsUnknown  {#RightsUnknown data-text="RightsUnknown"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=94)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RightsUnknown.rights">
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Rights'>Rights</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SignalsUnknown  {#SignalsUnknown data-text="SignalsUnknown"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=86)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SignalsUnknown.signals">
            <td><code>signals</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Signals'>Signals</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SocketData  {#SocketData data-text="SocketData"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=26)*
<p>Data resulting from reading a socket.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SocketData.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SocketData.is_datagram">
            <td><code>is_datagram</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SocketDispositionUnknown  {#SocketDispositionUnknown data-text="SocketDispositionUnknown"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=99)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SocketDispositionUnknown.disposition">
            <td><code>disposition</code></td>
            <td>
                <code><a class='link' href='#SocketDisposition'>SocketDisposition</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SocketTypeUnknown  {#SocketTypeUnknown data-text="SocketTypeUnknown"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=104)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SocketTypeUnknown.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#SocketType'>SocketType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Socket_CreateSocket_Response  {#Socket_CreateSocket_Response data-text="Socket_CreateSocket_Response"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=38)*

&lt;EMPTY&gt;

### Socket_ReadSocketStreamingStart_Response  {#Socket_ReadSocketStreamingStart_Response data-text="Socket_ReadSocketStreamingStart_Response"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=71)*

&lt;EMPTY&gt;

### Socket_ReadSocketStreamingStop_Response  {#Socket_ReadSocketStreamingStop_Response data-text="Socket_ReadSocketStreamingStop_Response"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=76)*

&lt;EMPTY&gt;

### Socket_SetSocketDisposition_Response  {#Socket_SetSocketDisposition_Response data-text="Socket_SetSocketDisposition_Response"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=45)*

&lt;EMPTY&gt;

### Socket_WriteSocket_Response  {#Socket_WriteSocket_Response data-text="Socket_WriteSocket_Response"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=62)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Socket_WriteSocket_Response.wrote">
            <td><code>wrote</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamingReadInProgress  {#StreamingReadInProgress data-text="StreamingReadInProgress"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=69)*

&lt;EMPTY&gt;

### Vmo_CreateVmo_Response  {#Vmo_CreateVmo_Response data-text="Vmo_CreateVmo_Response"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=23)*

&lt;EMPTY&gt;

### Vmo_GetVmoSize_Response  {#Vmo_GetVmoSize_Response data-text="Vmo_GetVmoSize_Response"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=44)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Vmo_GetVmoSize_Response.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Vmo_GetVmoStreamSize_Response  {#Vmo_GetVmoStreamSize_Response data-text="Vmo_GetVmoStreamSize_Response"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=57)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Vmo_GetVmoStreamSize_Response.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Vmo_ReadVmo_Response  {#Vmo_ReadVmo_Response data-text="Vmo_ReadVmo_Response"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=30)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Vmo_ReadVmo_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Vmo_SetVmoSize_Response  {#Vmo_SetVmoSize_Response data-text="Vmo_SetVmoSize_Response"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=52)*

&lt;EMPTY&gt;

### Vmo_SetVmoStreamSize_Response  {#Vmo_SetVmoStreamSize_Response data-text="Vmo_SetVmoStreamSize_Response"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=65)*

&lt;EMPTY&gt;

### Vmo_WriteVmo_Response  {#Vmo_WriteVmo_Response data-text="Vmo_WriteVmo_Response"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=39)*

&lt;EMPTY&gt;

### WriteSocketError  {#WriteSocketError data-text="WriteSocketError"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=7)*
<p>Result from a socket write operation.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WriteSocketError.error">
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WriteSocketError.wrote">
            <td><code>wrote</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WrongHandleType  {#WrongHandleType data-text="WrongHandleType"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=61)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WrongHandleType.expected">
            <td><code>expected</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#ObjType'>ObjType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WrongHandleType.got">
            <td><code>got</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#ObjType'>ObjType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WroteToSelf  {#WroteToSelf data-text="WroteToSelf"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=76)*

&lt;EMPTY&gt;


## **ENUMS**

### SocketDisposition [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SocketDisposition data-text="SocketDisposition"}
Type: <code>uint32</code>

*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=13)*
<p>Socket disposition.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SocketDisposition.NO_CHANGE">
<td><h3 id="SocketDisposition.NO_CHANGE" class="add-link hide-from-toc">NO_CHANGE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="SocketDisposition.WRITE_ENABLED">
<td><h3 id="SocketDisposition.WRITE_ENABLED" class="add-link hide-from-toc">WRITE_ENABLED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SocketDisposition.WRITE_DISABLED">
<td><h3 id="SocketDisposition.WRITE_DISABLED" class="add-link hide-from-toc">WRITE_DISABLED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### SocketType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SocketType data-text="SocketType"}
Type: <code>uint32</code>

*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=20)*
<p>Socket type.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SocketType.STREAM">
<td><h3 id="SocketType.STREAM" class="add-link hide-from-toc">STREAM</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="SocketType.DATAGRAM">
<td><h3 id="SocketType.DATAGRAM" class="add-link hide-from-toc">DATAGRAM</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>



## **UNIONS**

### ChannelSent [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ChannelSent data-text="ChannelSent"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=66)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ChannelSent.message">
<td><h3 id="ChannelSent.message" class="add-link hide-from-toc">1</h3></td>
            <td><code>message</code></td>
            <td>
                <code><a class='link' href='#ChannelMessage'>ChannelMessage</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ChannelSent.stopped">
<td><h3 id="ChannelSent.stopped" class="add-link hide-from-toc">2</h3></td>
            <td><code>stopped</code></td>
            <td>
                <code><a class='link' href='#AioStopped'>AioStopped</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Channel_CreateChannel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Channel_CreateChannel_Result data-text="Channel_CreateChannel_Result"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=27)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Channel_CreateChannel_Result.response">
<td><h3 id="Channel_CreateChannel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Channel_CreateChannel_Response'>Channel_CreateChannel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_CreateChannel_Result.err">
<td><h3 id="Channel_CreateChannel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_CreateChannel_Result.framework_err">
<td><h3 id="Channel_CreateChannel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Channel_ReadChannelStreamingStart_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Channel_ReadChannelStreamingStart_Result data-text="Channel_ReadChannelStreamingStart_Result"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=56)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Channel_ReadChannelStreamingStart_Result.response">
<td><h3 id="Channel_ReadChannelStreamingStart_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Channel_ReadChannelStreamingStart_Response'>Channel_ReadChannelStreamingStart_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_ReadChannelStreamingStart_Result.err">
<td><h3 id="Channel_ReadChannelStreamingStart_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_ReadChannelStreamingStart_Result.framework_err">
<td><h3 id="Channel_ReadChannelStreamingStart_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Channel_ReadChannelStreamingStop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Channel_ReadChannelStreamingStop_Result data-text="Channel_ReadChannelStreamingStop_Result"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=61)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Channel_ReadChannelStreamingStop_Result.response">
<td><h3 id="Channel_ReadChannelStreamingStop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Channel_ReadChannelStreamingStop_Response'>Channel_ReadChannelStreamingStop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_ReadChannelStreamingStop_Result.err">
<td><h3 id="Channel_ReadChannelStreamingStop_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_ReadChannelStreamingStop_Result.framework_err">
<td><h3 id="Channel_ReadChannelStreamingStop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Channel_ReadChannel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Channel_ReadChannel_Result data-text="Channel_ReadChannel_Result"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=37)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Channel_ReadChannel_Result.response">
<td><h3 id="Channel_ReadChannel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ChannelMessage'>ChannelMessage</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_ReadChannel_Result.err">
<td><h3 id="Channel_ReadChannel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_ReadChannel_Result.framework_err">
<td><h3 id="Channel_ReadChannel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Channel_WriteChannel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Channel_WriteChannel_Result data-text="Channel_WriteChannel_Result"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=49)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Channel_WriteChannel_Result.response">
<td><h3 id="Channel_WriteChannel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Channel_WriteChannel_Response'>Channel_WriteChannel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_WriteChannel_Result.err">
<td><h3 id="Channel_WriteChannel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#WriteChannelError'>WriteChannelError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel_WriteChannel_Result.framework_err">
<td><h3 id="Channel_WriteChannel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Error [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Error data-text="Error"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=36)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Error.target_error">
<td><h3 id="Error.target_error" class="add-link hide-from-toc">1</h3></td>
            <td><code>target_error</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
            <td><p>An error produced by interacting with the handle itself.</p>
</td>
        </tr>
        <tr id="Error.bad_handle_id">
<td><h3 id="Error.bad_handle_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>bad_handle_id</code></td>
            <td>
                <code><a class='link' href='#BadHandleId'>BadHandleId</a></code>
            </td>
            <td><p>An invalid handle ID was given.</p>
</td>
        </tr>
        <tr id="Error.new_handle_id_out_of_range">
<td><h3 id="Error.new_handle_id_out_of_range" class="add-link hide-from-toc">3</h3></td>
            <td><code>new_handle_id_out_of_range</code></td>
            <td>
                <code><a class='link' href='#NewHandleIdOutOfRange'>NewHandleIdOutOfRange</a></code>
            </td>
            <td><p>We passed a <code>NewHandleId</code> that contained an ID with a 1 in the most
significant bit.</p>
</td>
        </tr>
        <tr id="Error.new_handle_id_reused">
<td><h3 id="Error.new_handle_id_reused" class="add-link hide-from-toc">4</h3></td>
            <td><code>new_handle_id_reused</code></td>
            <td>
                <code><a class='link' href='#NewHandleIdReused'>NewHandleIdReused</a></code>
            </td>
            <td><p>We passed a <code>NewHandleId</code> that collides with an already-allocated handle.</p>
</td>
        </tr>
        <tr id="Error.wrong_handle_type">
<td><h3 id="Error.wrong_handle_type" class="add-link hide-from-toc">5</h3></td>
            <td><code>wrong_handle_type</code></td>
            <td>
                <code><a class='link' href='#WrongHandleType'>WrongHandleType</a></code>
            </td>
            <td><p>The handle used is not of the right type for the operation requested.</p>
</td>
        </tr>
        <tr id="Error.streaming_read_in_progress">
<td><h3 id="Error.streaming_read_in_progress" class="add-link hide-from-toc">6</h3></td>
            <td><code>streaming_read_in_progress</code></td>
            <td>
                <code><a class='link' href='#StreamingReadInProgress'>StreamingReadInProgress</a></code>
            </td>
            <td><p>Occurs when we try to start streaming reading twice on the same handle,
or try to directly read from a handle which we are already
streaming reading from.</p>
</td>
        </tr>
        <tr id="Error.no_read_in_progress">
<td><h3 id="Error.no_read_in_progress" class="add-link hide-from-toc">7</h3></td>
            <td><code>no_read_in_progress</code></td>
            <td>
                <code><a class='link' href='#NoReadInProgress'>NoReadInProgress</a></code>
            </td>
            <td><p>We tried to stop streaming reading on a handle we weren't streaming reads
from to begin with.</p>
</td>
        </tr>
        <tr id="Error.wrote_to_self">
<td><h3 id="Error.wrote_to_self" class="add-link hide-from-toc">8</h3></td>
            <td><code>wrote_to_self</code></td>
            <td>
                <code><a class='link' href='#WroteToSelf'>WroteToSelf</a></code>
            </td>
            <td><p>We tried to write a channel into itself.</p>
</td>
        </tr>
        <tr id="Error.closed_during_read">
<td><h3 id="Error.closed_during_read" class="add-link hide-from-toc">9</h3></td>
            <td><code>closed_during_read</code></td>
            <td>
                <code><a class='link' href='#ClosedDuringRead'>ClosedDuringRead</a></code>
            </td>
            <td><p>We received a request to close or transfer a handle while we were waiting
to read from it.</p>
</td>
        </tr>
        <tr id="Error.signals_unknown">
<td><h3 id="Error.signals_unknown" class="add-link hide-from-toc">10</h3></td>
            <td><code>signals_unknown</code></td>
            <td>
                <code><a class='link' href='#SignalsUnknown'>SignalsUnknown</a></code>
            </td>
            <td><p>The flexible features of this protocol allowed the client to send us
signals that we didn't actually understand, and we couldn't proceed
safely without knowing what they were. The signals field should contain
only the signals that weren't understood.</p>
</td>
        </tr>
        <tr id="Error.rights_unknown">
<td><h3 id="Error.rights_unknown" class="add-link hide-from-toc">11</h3></td>
            <td><code>rights_unknown</code></td>
            <td>
                <code><a class='link' href='#RightsUnknown'>RightsUnknown</a></code>
            </td>
            <td><p>The flexible features of this protocol allowed the client to send us
rights that we didn't actually understand, and we couldn't proceed safely
without knowing what they were. The rights field should contain only the
rights that weren't understood.</p>
</td>
        </tr>
        <tr id="Error.socket_disposition_unknown">
<td><h3 id="Error.socket_disposition_unknown" class="add-link hide-from-toc">12</h3></td>
            <td><code>socket_disposition_unknown</code></td>
            <td>
                <code><a class='link' href='#SocketDispositionUnknown'>SocketDispositionUnknown</a></code>
            </td>
            <td><p>The client used a socket disposition that the FDomain did not recognize.</p>
</td>
        </tr>
        <tr id="Error.socket_type_unknown">
<td><h3 id="Error.socket_type_unknown" class="add-link hide-from-toc">13</h3></td>
            <td><code>socket_type_unknown</code></td>
            <td>
                <code><a class='link' href='#SocketTypeUnknown'>SocketTypeUnknown</a></code>
            </td>
            <td><p>The client used a socket type that the FDomain did not recognize.</p>
</td>
        </tr>
</table>

### EventPair_CreateEventPair_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#EventPair_CreateEventPair_Result data-text="EventPair_CreateEventPair_Result"}
*Defined in [fuchsia.fdomain/event_pair.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/event_pair.fidl;l=12)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="EventPair_CreateEventPair_Result.response">
<td><h3 id="EventPair_CreateEventPair_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EventPair_CreateEventPair_Response'>EventPair_CreateEventPair_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="EventPair_CreateEventPair_Result.err">
<td><h3 id="EventPair_CreateEventPair_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="EventPair_CreateEventPair_Result.framework_err">
<td><h3 id="EventPair_CreateEventPair_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Event_CreateEvent_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Event_CreateEvent_Result data-text="Event_CreateEvent_Result"}
*Defined in [fuchsia.fdomain/event.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/event.fidl;l=12)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Event_CreateEvent_Result.response">
<td><h3 id="Event_CreateEvent_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Event_CreateEvent_Response'>Event_CreateEvent_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Event_CreateEvent_Result.err">
<td><h3 id="Event_CreateEvent_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Event_CreateEvent_Result.framework_err">
<td><h3 id="Event_CreateEvent_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### FDomain_Close_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FDomain_Close_Result data-text="FDomain_Close_Result"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=146)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FDomain_Close_Result.response">
<td><h3 id="FDomain_Close_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FDomain_Close_Response'>FDomain_Close_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_Close_Result.err">
<td><h3 id="FDomain_Close_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_Close_Result.framework_err">
<td><h3 id="FDomain_Close_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### FDomain_Duplicate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FDomain_Duplicate_Result data-text="FDomain_Duplicate_Result"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=153)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FDomain_Duplicate_Result.response">
<td><h3 id="FDomain_Duplicate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FDomain_Duplicate_Response'>FDomain_Duplicate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_Duplicate_Result.err">
<td><h3 id="FDomain_Duplicate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_Duplicate_Result.framework_err">
<td><h3 id="FDomain_Duplicate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### FDomain_GetKoid_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FDomain_GetKoid_Result data-text="FDomain_GetKoid_Result"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=190)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FDomain_GetKoid_Result.response">
<td><h3 id="FDomain_GetKoid_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FDomain_GetKoid_Response'>FDomain_GetKoid_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_GetKoid_Result.err">
<td><h3 id="FDomain_GetKoid_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_GetKoid_Result.framework_err">
<td><h3 id="FDomain_GetKoid_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### FDomain_GetNamespace_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FDomain_GetNamespace_Result data-text="FDomain_GetNamespace_Result"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=141)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FDomain_GetNamespace_Result.response">
<td><h3 id="FDomain_GetNamespace_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FDomain_GetNamespace_Response'>FDomain_GetNamespace_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_GetNamespace_Result.err">
<td><h3 id="FDomain_GetNamespace_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_GetNamespace_Result.framework_err">
<td><h3 id="FDomain_GetNamespace_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### FDomain_Replace_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FDomain_Replace_Result data-text="FDomain_Replace_Result"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=161)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FDomain_Replace_Result.response">
<td><h3 id="FDomain_Replace_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FDomain_Replace_Response'>FDomain_Replace_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_Replace_Result.err">
<td><h3 id="FDomain_Replace_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_Replace_Result.framework_err">
<td><h3 id="FDomain_Replace_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### FDomain_SignalPeer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FDomain_SignalPeer_Result data-text="FDomain_SignalPeer_Result"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=175)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FDomain_SignalPeer_Result.response">
<td><h3 id="FDomain_SignalPeer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FDomain_SignalPeer_Response'>FDomain_SignalPeer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_SignalPeer_Result.err">
<td><h3 id="FDomain_SignalPeer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_SignalPeer_Result.framework_err">
<td><h3 id="FDomain_SignalPeer_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### FDomain_Signal_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FDomain_Signal_Result data-text="FDomain_Signal_Result"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=168)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FDomain_Signal_Result.response">
<td><h3 id="FDomain_Signal_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FDomain_Signal_Response'>FDomain_Signal_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_Signal_Result.err">
<td><h3 id="FDomain_Signal_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_Signal_Result.framework_err">
<td><h3 id="FDomain_Signal_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### FDomain_WaitForSignals_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FDomain_WaitForSignals_Result data-text="FDomain_WaitForSignals_Result"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=182)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FDomain_WaitForSignals_Result.response">
<td><h3 id="FDomain_WaitForSignals_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FDomain_WaitForSignals_Response'>FDomain_WaitForSignals_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_WaitForSignals_Result.err">
<td><h3 id="FDomain_WaitForSignals_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_WaitForSignals_Result.framework_err">
<td><h3 id="FDomain_WaitForSignals_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### HandleOp [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#HandleOp data-text="HandleOp"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=112)*
<p>A handle, paired with an operation to perform on that handle (move or
duplicate).</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="HandleOp.move">
<td><h3 id="HandleOp.move" class="add-link hide-from-toc">1</h3></td>
            <td><code>move</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="HandleOp.duplicate">
<td><h3 id="HandleOp.duplicate" class="add-link hide-from-toc">2</h3></td>
            <td><code>duplicate</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Handles [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Handles data-text="Handles"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=45)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Handles.handles">
<td><h3 id="Handles.handles" class="add-link hide-from-toc">1</h3></td>
            <td><code>handles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleId'>HandleId</a>&gt;:64</code>
            </td>
            <td></td>
        </tr>
        <tr id="Handles.dispositions">
<td><h3 id="Handles.dispositions" class="add-link hide-from-toc">2</h3></td>
            <td><code>dispositions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleDisposition'>HandleDisposition</a>&gt;:64</code>
            </td>
            <td></td>
        </tr>
</table>

### SocketMessage [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SocketMessage data-text="SocketMessage"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=81)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SocketMessage.data">
<td><h3 id="SocketMessage.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#SocketData'>SocketData</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SocketMessage.stopped">
<td><h3 id="SocketMessage.stopped" class="add-link hide-from-toc">2</h3></td>
            <td><code>stopped</code></td>
            <td>
                <code><a class='link' href='#AioStopped'>AioStopped</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_CreateSocket_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_CreateSocket_Result data-text="Socket_CreateSocket_Result"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=38)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_CreateSocket_Result.response">
<td><h3 id="Socket_CreateSocket_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_CreateSocket_Response'>Socket_CreateSocket_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_CreateSocket_Result.err">
<td><h3 id="Socket_CreateSocket_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_CreateSocket_Result.framework_err">
<td><h3 id="Socket_CreateSocket_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_ReadSocketStreamingStart_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_ReadSocketStreamingStart_Result data-text="Socket_ReadSocketStreamingStart_Result"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=71)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_ReadSocketStreamingStart_Result.response">
<td><h3 id="Socket_ReadSocketStreamingStart_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_ReadSocketStreamingStart_Response'>Socket_ReadSocketStreamingStart_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_ReadSocketStreamingStart_Result.err">
<td><h3 id="Socket_ReadSocketStreamingStart_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_ReadSocketStreamingStart_Result.framework_err">
<td><h3 id="Socket_ReadSocketStreamingStart_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_ReadSocketStreamingStop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_ReadSocketStreamingStop_Result data-text="Socket_ReadSocketStreamingStop_Result"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=76)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_ReadSocketStreamingStop_Result.response">
<td><h3 id="Socket_ReadSocketStreamingStop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_ReadSocketStreamingStop_Response'>Socket_ReadSocketStreamingStop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_ReadSocketStreamingStop_Result.err">
<td><h3 id="Socket_ReadSocketStreamingStop_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_ReadSocketStreamingStop_Result.framework_err">
<td><h3 id="Socket_ReadSocketStreamingStop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_ReadSocket_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_ReadSocket_Result data-text="Socket_ReadSocket_Result"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=52)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_ReadSocket_Result.response">
<td><h3 id="Socket_ReadSocket_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SocketData'>SocketData</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_ReadSocket_Result.err">
<td><h3 id="Socket_ReadSocket_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_ReadSocket_Result.framework_err">
<td><h3 id="Socket_ReadSocket_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_SetSocketDisposition_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_SetSocketDisposition_Result data-text="Socket_SetSocketDisposition_Result"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=45)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_SetSocketDisposition_Result.response">
<td><h3 id="Socket_SetSocketDisposition_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_SetSocketDisposition_Response'>Socket_SetSocketDisposition_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_SetSocketDisposition_Result.err">
<td><h3 id="Socket_SetSocketDisposition_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_SetSocketDisposition_Result.framework_err">
<td><h3 id="Socket_SetSocketDisposition_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_WriteSocket_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_WriteSocket_Result data-text="Socket_WriteSocket_Result"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=62)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_WriteSocket_Result.response">
<td><h3 id="Socket_WriteSocket_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_WriteSocket_Response'>Socket_WriteSocket_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_WriteSocket_Result.err">
<td><h3 id="Socket_WriteSocket_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#WriteSocketError'>WriteSocketError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_WriteSocket_Result.framework_err">
<td><h3 id="Socket_WriteSocket_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Vmo_CreateVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vmo_CreateVmo_Result data-text="Vmo_CreateVmo_Result"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=23)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vmo_CreateVmo_Result.response">
<td><h3 id="Vmo_CreateVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vmo_CreateVmo_Response'>Vmo_CreateVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_CreateVmo_Result.err">
<td><h3 id="Vmo_CreateVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_CreateVmo_Result.framework_err">
<td><h3 id="Vmo_CreateVmo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Vmo_GetVmoSize_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vmo_GetVmoSize_Result data-text="Vmo_GetVmoSize_Result"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=44)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vmo_GetVmoSize_Result.response">
<td><h3 id="Vmo_GetVmoSize_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vmo_GetVmoSize_Response'>Vmo_GetVmoSize_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_GetVmoSize_Result.err">
<td><h3 id="Vmo_GetVmoSize_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_GetVmoSize_Result.framework_err">
<td><h3 id="Vmo_GetVmoSize_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Vmo_GetVmoStreamSize_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vmo_GetVmoStreamSize_Result data-text="Vmo_GetVmoStreamSize_Result"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=57)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vmo_GetVmoStreamSize_Result.response">
<td><h3 id="Vmo_GetVmoStreamSize_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vmo_GetVmoStreamSize_Response'>Vmo_GetVmoStreamSize_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_GetVmoStreamSize_Result.err">
<td><h3 id="Vmo_GetVmoStreamSize_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_GetVmoStreamSize_Result.framework_err">
<td><h3 id="Vmo_GetVmoStreamSize_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Vmo_ReadVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vmo_ReadVmo_Result data-text="Vmo_ReadVmo_Result"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=30)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vmo_ReadVmo_Result.response">
<td><h3 id="Vmo_ReadVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vmo_ReadVmo_Response'>Vmo_ReadVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_ReadVmo_Result.err">
<td><h3 id="Vmo_ReadVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_ReadVmo_Result.framework_err">
<td><h3 id="Vmo_ReadVmo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Vmo_SetVmoSize_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vmo_SetVmoSize_Result data-text="Vmo_SetVmoSize_Result"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=52)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vmo_SetVmoSize_Result.response">
<td><h3 id="Vmo_SetVmoSize_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vmo_SetVmoSize_Response'>Vmo_SetVmoSize_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_SetVmoSize_Result.err">
<td><h3 id="Vmo_SetVmoSize_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_SetVmoSize_Result.framework_err">
<td><h3 id="Vmo_SetVmoSize_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Vmo_SetVmoStreamSize_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vmo_SetVmoStreamSize_Result data-text="Vmo_SetVmoStreamSize_Result"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=65)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vmo_SetVmoStreamSize_Result.response">
<td><h3 id="Vmo_SetVmoStreamSize_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vmo_SetVmoStreamSize_Response'>Vmo_SetVmoStreamSize_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_SetVmoStreamSize_Result.err">
<td><h3 id="Vmo_SetVmoStreamSize_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_SetVmoStreamSize_Result.framework_err">
<td><h3 id="Vmo_SetVmoStreamSize_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Vmo_WriteVmo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vmo_WriteVmo_Result data-text="Vmo_WriteVmo_Result"}
*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=39)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vmo_WriteVmo_Result.response">
<td><h3 id="Vmo_WriteVmo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vmo_WriteVmo_Response'>Vmo_WriteVmo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_WriteVmo_Result.err">
<td><h3 id="Vmo_WriteVmo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vmo_WriteVmo_Result.framework_err">
<td><h3 id="Vmo_WriteVmo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WriteChannelError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WriteChannelError data-text="WriteChannelError"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=10)*
<p>Result from a channel write operation.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WriteChannelError.error">
<td><h3 id="WriteChannelError.error" class="add-link hide-from-toc">1</h3></td>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WriteChannelError.op_errors">
<td><h3 id="WriteChannelError.op_errors" class="add-link hide-from-toc">2</h3></td>
            <td><code>op_errors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Error'>Error</a>?&gt;</code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### VmoOptions [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VmoOptions data-text="VmoOptions"}
Type: <code>uint32</code>

*Defined in [fuchsia.fdomain/vmo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/vmo.fidl;l=8)*
<p>Options for creating a VMO.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VmoOptions.RESIZABLE">
<td><h3 id="VmoOptions.RESIZABLE" class="add-link hide-from-toc">RESIZABLE</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="VmoOptions.TRAP_DIRTY">
<td><h3 id="VmoOptions.TRAP_DIRTY" class="add-link hide-from-toc">TRAP_DIRTY</h3></td>
            <td>8</td>
            <td></td>
        </tr>
        <tr id="VmoOptions.UNBOUNDED">
<td><h3 id="VmoOptions.UNBOUNDED" class="add-link hide-from-toc">UNBOUNDED</h3></td>
            <td>16</td>
            <td></td>
        </tr>
</table>


