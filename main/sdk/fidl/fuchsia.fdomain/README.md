<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.fdomain

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Channel {#Channel}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=22)*


### CreateChannel {#Channel.CreateChannel}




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
                <code>vector&lt;uint8&gt;</code>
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


### CreateEvent {#Event.CreateEvent}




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


### CreateEventPair {#EventPair.CreateEventPair}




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
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=135)*


### AcknowledgeWriteError {#FDomain.AcknowledgeWriteError}




#### Request {#FDomain.AcknowledgeWriteError_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleId'>HandleId</a></code>
            </td>
        </tr>
</table>


#### Response {#FDomain.AcknowledgeWriteError_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#FDomain_AcknowledgeWriteError_Result'>FDomain_AcknowledgeWriteError_Result</a></code>
            </td>
        </tr>
</table>

### Close {#FDomain.Close}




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

### Duplicate {#FDomain.Duplicate}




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

### GetNamespace {#FDomain.GetNamespace}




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

### OnChannelStreamingData {#FDomain.OnChannelStreamingData}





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

### Replace {#FDomain.Replace}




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

### Signal {#FDomain.Signal}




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
                <code>vector&lt;uint8&gt;</code>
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

## Socket {#Socket}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=27)*


### CreateSocket {#Socket.CreateSocket}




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


## **STRUCTS**

### AioStopped  {#AioStopped data-text="AioStopped"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=32)*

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
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=15)*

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
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=26)*

&lt;EMPTY&gt;

### Channel_ReadChannelStreamingStart_Response  {#Channel_ReadChannelStreamingStart_Response data-text="Channel_ReadChannelStreamingStart_Response"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=53)*

&lt;EMPTY&gt;

### Channel_ReadChannelStreamingStop_Response  {#Channel_ReadChannelStreamingStop_Response data-text="Channel_ReadChannelStreamingStop_Response"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=58)*

&lt;EMPTY&gt;

### Channel_WriteChannel_Response  {#Channel_WriteChannel_Response data-text="Channel_WriteChannel_Response"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=46)*

&lt;EMPTY&gt;

### ClosedDuringRead  {#ClosedDuringRead data-text="ClosedDuringRead"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=87)*

&lt;EMPTY&gt;

### ErrorPending  {#ErrorPending data-text="ErrorPending"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=77)*

&lt;EMPTY&gt;

### EventPair_CreateEventPair_Response  {#EventPair_CreateEventPair_Response data-text="EventPair_CreateEventPair_Response"}
*Defined in [fuchsia.fdomain/event_pair.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/event_pair.fidl;l=12)*

&lt;EMPTY&gt;

### Event_CreateEvent_Response  {#Event_CreateEvent_Response data-text="Event_CreateEvent_Response"}
*Defined in [fuchsia.fdomain/event.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/event.fidl;l=12)*

&lt;EMPTY&gt;

### FDomain_AcknowledgeWriteError_Response  {#FDomain_AcknowledgeWriteError_Response data-text="FDomain_AcknowledgeWriteError_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=196)*

&lt;EMPTY&gt;

### FDomain_Close_Response  {#FDomain_Close_Response data-text="FDomain_Close_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=150)*

&lt;EMPTY&gt;

### FDomain_Duplicate_Response  {#FDomain_Duplicate_Response data-text="FDomain_Duplicate_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=157)*

&lt;EMPTY&gt;

### FDomain_GetNamespace_Response  {#FDomain_GetNamespace_Response data-text="FDomain_GetNamespace_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=145)*

&lt;EMPTY&gt;

### FDomain_Replace_Response  {#FDomain_Replace_Response data-text="FDomain_Replace_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=165)*

&lt;EMPTY&gt;

### FDomain_SignalPeer_Response  {#FDomain_SignalPeer_Response data-text="FDomain_SignalPeer_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=179)*

&lt;EMPTY&gt;

### FDomain_Signal_Response  {#FDomain_Signal_Response data-text="FDomain_Signal_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=172)*

&lt;EMPTY&gt;

### FDomain_WaitForSignals_Response  {#FDomain_WaitForSignals_Response data-text="FDomain_WaitForSignals_Response"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=186)*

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
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=125)*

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
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NoErrorPending  {#NoErrorPending data-text="NoErrorPending"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=80)*

&lt;EMPTY&gt;

### NoReadInProgress  {#NoReadInProgress data-text="NoReadInProgress"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=73)*

&lt;EMPTY&gt;

### RightsUnknown  {#RightsUnknown data-text="RightsUnknown"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=101)*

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
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=93)*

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

### SocketDispositionUnknown  {#SocketDispositionUnknown data-text="SocketDispositionUnknown"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=106)*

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
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=111)*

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
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=32)*

&lt;EMPTY&gt;

### Socket_ReadSocketStreamingStart_Response  {#Socket_ReadSocketStreamingStart_Response data-text="Socket_ReadSocketStreamingStart_Response"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=67)*

&lt;EMPTY&gt;

### Socket_ReadSocketStreamingStop_Response  {#Socket_ReadSocketStreamingStop_Response data-text="Socket_ReadSocketStreamingStop_Response"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=72)*

&lt;EMPTY&gt;

### Socket_ReadSocket_Response  {#Socket_ReadSocket_Response data-text="Socket_ReadSocket_Response"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=46)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Socket_ReadSocket_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Socket_SetSocketDisposition_Response  {#Socket_SetSocketDisposition_Response data-text="Socket_SetSocketDisposition_Response"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=39)*

&lt;EMPTY&gt;

### Socket_WriteSocket_Response  {#Socket_WriteSocket_Response data-text="Socket_WriteSocket_Response"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=58)*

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

### WriteSocketError  {#WriteSocketError data-text="WriteSocketError"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=7)*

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
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=83)*

&lt;EMPTY&gt;


## **ENUMS**

### SocketDisposition [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SocketDisposition data-text="SocketDisposition"}
Type: <code>uint32</code>

*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=13)*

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
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=63)*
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
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=26)*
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
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=53)*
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
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=58)*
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
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=36)*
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
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=46)*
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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.bad_handle_id">
<td><h3 id="Error.bad_handle_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>bad_handle_id</code></td>
            <td>
                <code><a class='link' href='#BadHandleId'>BadHandleId</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.new_handle_id_out_of_range">
<td><h3 id="Error.new_handle_id_out_of_range" class="add-link hide-from-toc">3</h3></td>
            <td><code>new_handle_id_out_of_range</code></td>
            <td>
                <code><a class='link' href='#NewHandleIdOutOfRange'>NewHandleIdOutOfRange</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.new_handle_id_reused">
<td><h3 id="Error.new_handle_id_reused" class="add-link hide-from-toc">4</h3></td>
            <td><code>new_handle_id_reused</code></td>
            <td>
                <code><a class='link' href='#NewHandleIdReused'>NewHandleIdReused</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.wrong_handle_type">
<td><h3 id="Error.wrong_handle_type" class="add-link hide-from-toc">5</h3></td>
            <td><code>wrong_handle_type</code></td>
            <td>
                <code><a class='link' href='#WrongHandleType'>WrongHandleType</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.streaming_read_in_progress">
<td><h3 id="Error.streaming_read_in_progress" class="add-link hide-from-toc">6</h3></td>
            <td><code>streaming_read_in_progress</code></td>
            <td>
                <code><a class='link' href='#StreamingReadInProgress'>StreamingReadInProgress</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.no_read_in_progress">
<td><h3 id="Error.no_read_in_progress" class="add-link hide-from-toc">7</h3></td>
            <td><code>no_read_in_progress</code></td>
            <td>
                <code><a class='link' href='#NoReadInProgress'>NoReadInProgress</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.error_pending">
<td><h3 id="Error.error_pending" class="add-link hide-from-toc">8</h3></td>
            <td><code>error_pending</code></td>
            <td>
                <code><a class='link' href='#ErrorPending'>ErrorPending</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.no_error_pending">
<td><h3 id="Error.no_error_pending" class="add-link hide-from-toc">9</h3></td>
            <td><code>no_error_pending</code></td>
            <td>
                <code><a class='link' href='#NoErrorPending'>NoErrorPending</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.wrote_to_self">
<td><h3 id="Error.wrote_to_self" class="add-link hide-from-toc">10</h3></td>
            <td><code>wrote_to_self</code></td>
            <td>
                <code><a class='link' href='#WroteToSelf'>WroteToSelf</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.closed_during_read">
<td><h3 id="Error.closed_during_read" class="add-link hide-from-toc">11</h3></td>
            <td><code>closed_during_read</code></td>
            <td>
                <code><a class='link' href='#ClosedDuringRead'>ClosedDuringRead</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.signals_unknown">
<td><h3 id="Error.signals_unknown" class="add-link hide-from-toc">12</h3></td>
            <td><code>signals_unknown</code></td>
            <td>
                <code><a class='link' href='#SignalsUnknown'>SignalsUnknown</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.rights_unknown">
<td><h3 id="Error.rights_unknown" class="add-link hide-from-toc">13</h3></td>
            <td><code>rights_unknown</code></td>
            <td>
                <code><a class='link' href='#RightsUnknown'>RightsUnknown</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.socket_disposition_unknown">
<td><h3 id="Error.socket_disposition_unknown" class="add-link hide-from-toc">14</h3></td>
            <td><code>socket_disposition_unknown</code></td>
            <td>
                <code><a class='link' href='#SocketDispositionUnknown'>SocketDispositionUnknown</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Error.socket_type_unknown">
<td><h3 id="Error.socket_type_unknown" class="add-link hide-from-toc">15</h3></td>
            <td><code>socket_type_unknown</code></td>
            <td>
                <code><a class='link' href='#SocketTypeUnknown'>SocketTypeUnknown</a></code>
            </td>
            <td></td>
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

### FDomain_AcknowledgeWriteError_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FDomain_AcknowledgeWriteError_Result data-text="FDomain_AcknowledgeWriteError_Result"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=196)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FDomain_AcknowledgeWriteError_Result.response">
<td><h3 id="FDomain_AcknowledgeWriteError_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FDomain_AcknowledgeWriteError_Response'>FDomain_AcknowledgeWriteError_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_AcknowledgeWriteError_Result.err">
<td><h3 id="FDomain_AcknowledgeWriteError_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FDomain_AcknowledgeWriteError_Result.framework_err">
<td><h3 id="FDomain_AcknowledgeWriteError_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### FDomain_Close_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FDomain_Close_Result data-text="FDomain_Close_Result"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=150)*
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
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=157)*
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

### FDomain_GetNamespace_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FDomain_GetNamespace_Result data-text="FDomain_GetNamespace_Result"}
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=145)*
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
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=165)*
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
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=179)*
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
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=172)*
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
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=186)*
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
*Defined in [fuchsia.fdomain/protocol.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/protocol.fidl;l=118)*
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
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=42)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Handles.handles">
<td><h3 id="Handles.handles" class="add-link hide-from-toc">1</h3></td>
            <td><code>handles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleId'>HandleId</a>&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Handles.dispositions">
<td><h3 id="Handles.dispositions" class="add-link hide-from-toc">2</h3></td>
            <td><code>dispositions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleDisposition'>HandleDisposition</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### SocketMessage [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SocketMessage data-text="SocketMessage"}
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=77)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SocketMessage.data">
<td><h3 id="SocketMessage.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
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
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=32)*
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
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=67)*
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
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=72)*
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
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=46)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_ReadSocket_Result.response">
<td><h3 id="Socket_ReadSocket_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_ReadSocket_Response'>Socket_ReadSocket_Response</a></code>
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
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=39)*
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
*Defined in [fuchsia.fdomain/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/socket.fidl;l=58)*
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

### WriteChannelError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WriteChannelError data-text="WriteChannelError"}
*Defined in [fuchsia.fdomain/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fdomain/channel.fidl;l=9)*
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



