<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.bluetooth.hfp

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Call {#Call}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=377)*
<p>Controls the lifecycle of a call that has been routed through a headset. A
client that wishes to know when a call is terminated should keep this
protocol open until it has received a Terminated state update from the
WatchState call.  However, closing the protocol will also hang up the call
safely.</p>


### RequestActive {#Call.RequestActive}

<p>Request that the Call be set to the ONGOING_ACTIVE CallState.
This has the side effect of placing all other Calls that are routed to
this peer in the ONGOING_HELD call state if it succeeds.</p>



#### Request {#Call.RequestActive_Request}

&lt;EMPTY&gt;


### RequestHold {#Call.RequestHold}

<p>Request that the Call be set to the ONGOING_HELD CallState</p>



#### Request {#Call.RequestHold_Request}

&lt;EMPTY&gt;


### RequestTerminate {#Call.RequestTerminate}

<p>Request that the Call be TERMINATED.</p>



#### Request {#Call.RequestTerminate_Request}

&lt;EMPTY&gt;


### RequestTransferAudio {#Call.RequestTransferAudio}

<p>Request that the Call's audio be transfered to the Audio Gateway and
the call state set to TRANSFERRED_TO_AG.</p>



#### Request {#Call.RequestTransferAudio_Request}

&lt;EMPTY&gt;


### SendDtmfCode {#Call.SendDtmfCode}

<p>Send a code that the call manager or remote audio gateway peer should
transmit to its network connection. The request returns after the code
has been transmitted to the network.</p>
<p>Returns an error if the call manager or peer failed to transmit the code
to the network. Returning an error does not close the <code>Call</code> channel.
Possible errors include:</p>
<ul>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: DTMF transmission is not supported.</li>
<li><code>ZX_ERR_BAD_STATE</code>: The call is not in a state that can transmit DTMF
codes (for example, the call is not active).</li>
<li><code>ZX_ERR_UNAVAILABLE</code>: The network or peer is unavailable.</li>
<li><code>ZX_ERR_TIMED_OUT</code>: Transmitting the code timed out.</li>
<li><code>ZX_ERR_INTERNAL</code>: An internal error prevented transmitting the code.</li>
</ul>



#### Request {#Call.SendDtmfCode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#DtmfCode'>DtmfCode</a></code>
            </td>
        </tr>
</table>


#### Response {#Call.SendDtmfCode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Call_SendDtmfCode_Result'>Call_SendDtmfCode_Result</a></code>
            </td>
        </tr>
</table>

### WatchState {#Call.WatchState}

<p>A hanging get method for call state. See the <code>CallState</code> documentation
for information on possible states.</p>



#### Request {#Call.WatchState_Request}

&lt;EMPTY&gt;


#### Response {#Call.WatchState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#CallState'>CallState</a></code>
            </td>
        </tr>
</table>

## CallManager {#CallManager}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=90)*


### PeerConnected {#CallManager.PeerConnected}

<p>Signal that a peer that supports the HFP Hands-Free role is connected.</p>
<p><code>id</code> is the unique identifier associated with the peer.
<code>handle</code> is the channel that the call manager should use to manage
the peer. If the call manager does not intend to handle a given peer,
it must close the handle with a <code>ZX_ERR_UNAVAILABLE</code> epitaph.</p>
<p>Only one active <code>PeerHandler</code> channel is used for a given <code>id</code> at a
time. If the same peer connects again (for example, after reconnecting
or when a new connection replaces an existing one), the client closes
the previous <code>PeerHandler</code> channel before sending the new
<code>PeerConnected</code> request. Because <code>PeerConnected</code> and <code>PeerHandler</code>
operate on separate channels, the call manager may receive the new
<code>PeerConnected</code> request before observing <code>ZX_ERR_PEER_CLOSED</code> on the
previous <code>PeerHandler</code>. In that case, the call manager should replace
the existing <code>PeerHandler</code> for <code>id</code> with <code>handle</code> and close the previous
channel if it is still open.</p>
<p>Multiple concurrent PeerConnected requests can be made by the client.
The empty response is used as a flow control mechanism to allow the
client to limit the number of pending PeerConnected requests.</p>



#### Request {#CallManager.PeerConnected_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code>server_end:<a class='link' href='#PeerHandler'>PeerHandler</a></code>
            </td>
        </tr>
</table>


#### Response {#CallManager.PeerConnected_Response}

&lt;EMPTY&gt;

## HandsFree {#HandsFree}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=120)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>


### WatchPeerConnected {#HandsFree.WatchPeerConnected}

<p>Hanging get that waits for a a peer that supports the HFP Audio Gateway
role to connect.</p>
<p><code>id</code> is the unique identifier associated with the peer.</p>
<p><code>handle</code> is the channel that the client should use to manage the peer.
If the call manager does not intend to handle a given peer. it must
close the handle,</p>



#### Request {#HandsFree.WatchPeerConnected_Request}

&lt;EMPTY&gt;


#### Response {#HandsFree.WatchPeerConnected_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#HandsFree_WatchPeerConnected_Result'>HandsFree_WatchPeerConnected_Result</a></code>
            </td>
        </tr>
</table>

## HeadsetGain {#HeadsetGain}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=248)*
<p>Control Headset Speaker and Microphone gain and receive reports of current
values as specified in HFP v1.8, Section 4.29. This protocol is served by the
Hfp service.</p>
<p>Gain is represented as an absolute value on a scale from 0 to 15. 0 is the
minimum gain and 15 is the maximum gain. It is related to a particular
(implementation dependent) volume level controlled by the Headset.</p>
<p>Epitaphs:</p>
<p>This channel will be closed with a <code>ZX_ERR_ALREADY_BOUND</code> epitaph if there
is already an active <code>HeadsetGain</code> channel.</p>
<p>This channel will be closed with a <code>ZX_ERR_NOT_SUPPORTED</code> epitaph if the Hfp
service is not configured to support remote volume control or the peer
headset does not support remote volume control. If the channel is closed
with this error, the client should not attempt to reopen it using the
<code>PeerHandler::GainControl</code> request on the same PeerHandler connection.</p>
<p>This channel will be closed with a <code>ZX_ERR_INVALID_ARGUMENT</code> epitaph if
invalid arguments are passed to requests. See documentation on specific
requests for more details.</p>


### SetMicrophoneGain {#HeadsetGain.SetMicrophoneGain}

<p>Make a request to the Headset to set the microphone gain to <code>requested</code>.</p>
<p><code>requested</code> must be in the range [0-15] inclusive. Any values outside of
this range will result in the channel closing with a
<code>ZX_ERR_INVALID_ARGUMENT</code> epitaph.</p>



#### Request {#HeadsetGain.SetMicrophoneGain_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>requested</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


### SetSpeakerGain {#HeadsetGain.SetSpeakerGain}

<p>Make a request to the headset to set the speaker gain to <code>requested</code>.</p>
<p><code>requested</code> must be in the range [0-15] inclusive. Any values outside of
this range will result in the channel closing with a
<code>ZX_ERR_INVALID_ARGUMENT</code> epitaph.</p>



#### Request {#HeadsetGain.SetSpeakerGain_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>requested</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


### WatchMicrophoneGain {#HeadsetGain.WatchMicrophoneGain}

<p>Hanging get to watch for updates to the headset microphone gain. Responses
represent the current gain value that is set.</p>
<p>The returned <code>gain</code> value will always be in the range [0-15] inclusive.</p>



#### Request {#HeadsetGain.WatchMicrophoneGain_Request}

&lt;EMPTY&gt;


#### Response {#HeadsetGain.WatchMicrophoneGain_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>gain</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>

### WatchSpeakerGain {#HeadsetGain.WatchSpeakerGain}

<p>Hanging get to watch for updates to the headset speaker gain. Responses
represent the current gain value that is set.</p>
<p>The returned <code>gain</code> value will always be in the range [0-15] inclusive.</p>



#### Request {#HeadsetGain.WatchSpeakerGain_Request}

&lt;EMPTY&gt;


#### Response {#HeadsetGain.WatchSpeakerGain_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>gain</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>

## Hfp {#Hfp}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=77)*


### Register {#Hfp.Register}

<p>Register as the call manager for this device.</p>
<p>There can only be one call manager registered at a time. If one is
registered at the time a call to <code>Register</code> is made, the newer
CallManager channel will be closed.</p>
<p>A call manager can be unregistered by closing either end of the channel.</p>



#### Request {#Hfp.Register_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>manager</code></td>
            <td>
                <code>client_end:<a class='link' href='#CallManager'>CallManager</a></code>
            </td>
        </tr>
</table>


## PeerHandler {#PeerHandler}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=143)*
<p>The call manager or the hands-free server component will serve a call
handler protocol for each connected headset that it chooses to manage calls
through.</p>
<p>If the peer handler is closed by either channel endpoint, all protocols
associated with this peer handler are closed. This includes any Call, and
HeadsetGain protocols. Channels closed by a server end will include an
epitaph <code>ZX_ERR_HANDLE_CLOSED</code> in this situation.</p>


### GainControl {#PeerHandler.GainControl}

<p>Tear off protocol for Headset Gain.</p>
<p>Only one HeadsetGain protocol can be active for a PeerHandler protocol
at any given time. Older HeadsetGain protocols are given preference. If
a HeadsetGain protocol is active when a new GainControl request is made,
the new HeadsetGain protocol will be closed immediately.</p>



#### Request {#PeerHandler.GainControl_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>control</code></td>
            <td>
                <code>client_end:<a class='link' href='#HeadsetGain'>HeadsetGain</a></code>
            </td>
        </tr>
</table>


### QueryOperator {#PeerHandler.QueryOperator}

<p>Request the name of the network operator for the call manager or audio
gateway peer. A null value is returned if there is no operator name
available.</p>



#### Request {#PeerHandler.QueryOperator_Request}

&lt;EMPTY&gt;


#### Response {#PeerHandler.QueryOperator_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>operator</code></td>
            <td>
                <code>string:16?</code>
            </td>
        </tr>
</table>

### ReportHeadsetBatteryLevel {#PeerHandler.ReportHeadsetBatteryLevel}

<p>Report the headset battery level as a percentage in the range 0 to 100
inclusive. See HFP v1.8, Section 4.36.1.5 and the HFP HF Indicators
section of Bluetooth Assigned Numbers
(https://www.bluetooth.com/specifications/assigned-numbers/).</p>



#### Request {#PeerHandler.ReportHeadsetBatteryLevel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>level</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


### RequestOutgoingCall {#PeerHandler.RequestOutgoingCall}

<p>Used to request an outgoing call be initiated by the call manager or
audio gateway peer.  <code>RequestOutgoingCall</code> shall complete after the
outgoing call has been initiated and the corresponding <code>Call</code> protocol
has been returned via a <code>WatchNextCall</code> result.</p>
<p>An error is returned if the call could not be placed as requested.</p>
<ul>
<li>
<p>ZX_ERR_NOT_SUPPORTED can be used if the system does not support the
requested action.</p>
</li>
<li>
<p>ZX_ERR_ALREADY_EXISTS can be used if there is alreadya call in
progress and the system does not support additional calls.</p>
</li>
</ul>



#### Request {#PeerHandler.RequestOutgoingCall_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#CallAction'>CallAction</a></code>
            </td>
        </tr>
</table>


#### Response {#PeerHandler.RequestOutgoingCall_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PeerHandler_RequestOutgoingCall_Result'>PeerHandler_RequestOutgoingCall_Result</a></code>
            </td>
        </tr>
</table>

### SetNrecMode {#PeerHandler.SetNrecMode}

<p>Request by the HF to enable or disable the Noise Reduction/Echo Cancellation
functionality on the AG based on the <code>enabled</code> boolean.
A <code>ZX_ERR_NOT_SUPPORTED</code> error is returned if Noice Reduction/Echo
Cancellation is not supported by the device.</p>



#### Request {#PeerHandler.SetNrecMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#PeerHandler.SetNrecMode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PeerHandler_SetNrecMode_Result'>PeerHandler_SetNrecMode_Result</a></code>
            </td>
        </tr>
</table>

### SubscriberNumberInformation {#PeerHandler.SubscriberNumberInformation}

<p>Request subscriber numbers from the call manager or audio gateway peer.
There can be zero or more numbers returned. Sending more than 128
numbers is not supported at this time.</p>



#### Request {#PeerHandler.SubscriberNumberInformation_Request}

&lt;EMPTY&gt;


#### Response {#PeerHandler.SubscriberNumberInformation_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>numbers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Number'>Number</a>&gt;:128</code>
            </td>
        </tr>
</table>

### WatchNetworkInformation {#PeerHandler.WatchNetworkInformation}

<p>Hanging get to provide the Hfp service with an <code>update</code> on the
<code>NetworkInformation</code>. Any fields in <code>update</code> that are not present will
be treated as unmodified by the update.</p>
<p>The call manager or audio gateway peer <em>should</em> provide a fully
populated <code>update</code> when it is called for the first time.</p>
<p>The most up-to-date <code>NetworkInformation</code> is used during the connection
initialization process of the peer, and updates are propagated to the
peer if it supports AG Indicators.</p>



#### Request {#PeerHandler.WatchNetworkInformation_Request}

&lt;EMPTY&gt;


#### Response {#PeerHandler.WatchNetworkInformation_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>update</code></td>
            <td>
                <code><a class='link' href='#NetworkInformation'>NetworkInformation</a></code>
            </td>
        </tr>
</table>

### WatchNextCall {#PeerHandler.WatchNextCall}

<p>Hanging get which returns when a new call is initiated by the call
manager or audio gateway peer, or an ongoing call is transferred to the
headset.  <code>RequestOutgoingCall</code> can be called before or after
<code>WatchNextCall</code>.</p>



#### Request {#PeerHandler.WatchNextCall_Request}

&lt;EMPTY&gt;


#### Response {#PeerHandler.WatchNextCall_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>call</code></td>
            <td>
                <code><a class='link' href='#NextCall'>NextCall</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Call_SendDtmfCode_Response  {#Call_SendDtmfCode_Response data-text="Call_SendDtmfCode_Response"}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=415)*

&lt;EMPTY&gt;

### HandsFree_WatchPeerConnected_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandsFree_WatchPeerConnected_Response data-text="HandsFree_WatchPeerConnected_Response"}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=129)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HandsFree_WatchPeerConnected_Response.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="HandsFree_WatchPeerConnected_Response.handle">
            <td><code>handle</code></td>
            <td>
                <code>client_end:<a class='link' href='#PeerHandler'>PeerHandler</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PeerHandler_RequestOutgoingCall_Response  {#PeerHandler_RequestOutgoingCall_Response data-text="PeerHandler_RequestOutgoingCall_Response"}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=180)*

&lt;EMPTY&gt;

### PeerHandler_SetNrecMode_Response  {#PeerHandler_SetNrecMode_Response data-text="PeerHandler_SetNrecMode_Response"}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=204)*

&lt;EMPTY&gt;

### RedialLast  {#RedialLast data-text="RedialLast"}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=13)*
<p>Represents the action of redialing the last dialed number.</p>

&lt;EMPTY&gt;

### TransferActive  {#TransferActive data-text="TransferActive"}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=16)*
<p>Represents the action of transferring an active call to the Headset.</p>

&lt;EMPTY&gt;


## **ENUMS**

### CallDirection [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CallDirection data-text="CallDirection"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=311)*
<p>The direction of call initiation.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CallDirection.MOBILE_ORIGINATED">
<td><h3 id="CallDirection.MOBILE_ORIGINATED" class="add-link hide-from-toc">MOBILE_ORIGINATED</h3></td>
            <td><code>1</code></td>
            <td><p>Call originated on this device. This is also known as an Outgoing call.</p>
</td>
        </tr>
        <tr id="CallDirection.MOBILE_TERMINATED">
<td><h3 id="CallDirection.MOBILE_TERMINATED" class="add-link hide-from-toc">MOBILE_TERMINATED</h3></td>
            <td><code>2</code></td>
            <td><p>Call is terminated on this device. This is also known as an Incoming call.</p>
</td>
        </tr>
</table>

### CallState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CallState data-text="CallState"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=285)*
<p>Represents the valid states of a call.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CallState.OUTGOING_DIALING">
<td><h3 id="CallState.OUTGOING_DIALING" class="add-link hide-from-toc">OUTGOING_DIALING</h3></td>
            <td><code>1</code></td>
            <td><p>There is a callsetup procedure in progress for an outgoing call.
This state should not be set by the Call protocol client.
It is the initial state of an unanswered outgoing call.</p>
</td>
        </tr>
        <tr id="CallState.OUTGOING_ALERTING">
<td><h3 id="CallState.OUTGOING_ALERTING" class="add-link hide-from-toc">OUTGOING_ALERTING</h3></td>
            <td><code>2</code></td>
            <td><p>There is a callsetup procedure in progress for an outgoing call and the
remote party has been alerted to the callsetup. This state is an
optional transition from OUTGOING_DIALING.</p>
</td>
        </tr>
        <tr id="CallState.INCOMING_RINGING">
<td><h3 id="CallState.INCOMING_RINGING" class="add-link hide-from-toc">INCOMING_RINGING</h3></td>
            <td><code>3</code></td>
            <td><p>There is a callsetup procedure in progress for an incoming call.</p>
</td>
        </tr>
        <tr id="CallState.INCOMING_WAITING">
<td><h3 id="CallState.INCOMING_WAITING" class="add-link hide-from-toc">INCOMING_WAITING</h3></td>
            <td><code>4</code></td>
            <td><p>There is a callsetup procedure in progress for an incoming call.</p>
</td>
        </tr>
        <tr id="CallState.ONGOING_HELD">
<td><h3 id="CallState.ONGOING_HELD" class="add-link hide-from-toc">ONGOING_HELD</h3></td>
            <td><code>5</code></td>
            <td><p>A call is held.  Another call may be active or not.</p>
</td>
        </tr>
        <tr id="CallState.ONGOING_ACTIVE">
<td><h3 id="CallState.ONGOING_ACTIVE" class="add-link hide-from-toc">ONGOING_ACTIVE</h3></td>
            <td><code>6</code></td>
            <td><p>A call is active.</p>
</td>
        </tr>
        <tr id="CallState.TERMINATED">
<td><h3 id="CallState.TERMINATED" class="add-link hide-from-toc">TERMINATED</h3></td>
            <td><code>7</code></td>
            <td><p>The call has been terminated.</p>
</td>
        </tr>
        <tr id="CallState.TRANSFERRED_TO_AG">
<td><h3 id="CallState.TRANSFERRED_TO_AG" class="add-link hide-from-toc">TRANSFERRED_TO_AG</h3></td>
            <td><code>8</code></td>
            <td><p>The call has been transferred to the AG, after which the HF is no longer
tracking its state.</p>
</td>
        </tr>
</table>

### DtmfCode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DtmfCode data-text="DtmfCode"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=337)*
<p>Dual-tone multi-frequency signaling codes.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DtmfCode.ONE">
<td><h3 id="DtmfCode.ONE" class="add-link hide-from-toc">ONE</h3></td>
            <td><code>49</code></td>
            <td><p>Represented by ASCII "1" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.TWO">
<td><h3 id="DtmfCode.TWO" class="add-link hide-from-toc">TWO</h3></td>
            <td><code>50</code></td>
            <td><p>Represented by ASCII "2" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.THREE">
<td><h3 id="DtmfCode.THREE" class="add-link hide-from-toc">THREE</h3></td>
            <td><code>51</code></td>
            <td><p>Represented by ASCII "3" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.FOUR">
<td><h3 id="DtmfCode.FOUR" class="add-link hide-from-toc">FOUR</h3></td>
            <td><code>52</code></td>
            <td><p>Represented by ASCII "4" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.FIVE">
<td><h3 id="DtmfCode.FIVE" class="add-link hide-from-toc">FIVE</h3></td>
            <td><code>53</code></td>
            <td><p>Represented by ASCII "5" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.SIX">
<td><h3 id="DtmfCode.SIX" class="add-link hide-from-toc">SIX</h3></td>
            <td><code>54</code></td>
            <td><p>Represented by ASCII "6" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.SEVEN">
<td><h3 id="DtmfCode.SEVEN" class="add-link hide-from-toc">SEVEN</h3></td>
            <td><code>55</code></td>
            <td><p>Represented by ASCII "7" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.EIGHT">
<td><h3 id="DtmfCode.EIGHT" class="add-link hide-from-toc">EIGHT</h3></td>
            <td><code>56</code></td>
            <td><p>Represented by ASCII "8" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.NINE">
<td><h3 id="DtmfCode.NINE" class="add-link hide-from-toc">NINE</h3></td>
            <td><code>57</code></td>
            <td><p>Represented by ASCII "9" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.NUMBER_SIGN">
<td><h3 id="DtmfCode.NUMBER_SIGN" class="add-link hide-from-toc">NUMBER_SIGN</h3></td>
            <td><code>35</code></td>
            <td><p>Represented by ASCII "#" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.ZERO">
<td><h3 id="DtmfCode.ZERO" class="add-link hide-from-toc">ZERO</h3></td>
            <td><code>48</code></td>
            <td><p>Represented by ASCII "0" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.ASTERISK">
<td><h3 id="DtmfCode.ASTERISK" class="add-link hide-from-toc">ASTERISK</h3></td>
            <td><code>42</code></td>
            <td><p>Represented by ASCII "&#42;" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.A">
<td><h3 id="DtmfCode.A" class="add-link hide-from-toc">A</h3></td>
            <td><code>65</code></td>
            <td><p>Represented by ASCII "A" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.B">
<td><h3 id="DtmfCode.B" class="add-link hide-from-toc">B</h3></td>
            <td><code>66</code></td>
            <td><p>Represented by ASCII "B" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.C">
<td><h3 id="DtmfCode.C" class="add-link hide-from-toc">C</h3></td>
            <td><code>67</code></td>
            <td><p>Represented by ASCII "C" in AT commands.</p>
</td>
        </tr>
        <tr id="DtmfCode.D">
<td><h3 id="DtmfCode.D" class="add-link hide-from-toc">D</h3></td>
            <td><code>68</code></td>
            <td><p>Represented by ASCII "D" in AT commands.</p>
</td>
        </tr>
</table>

### SignalStrength [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SignalStrength data-text="SignalStrength"}
Type: <code>int8</code>

*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=21)*
<p>Represents the signal strength of a connection between the Audio Gateway and
a network.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SignalStrength.NONE">
<td><h3 id="SignalStrength.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="SignalStrength.VERY_LOW">
<td><h3 id="SignalStrength.VERY_LOW" class="add-link hide-from-toc">VERY_LOW</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="SignalStrength.LOW">
<td><h3 id="SignalStrength.LOW" class="add-link hide-from-toc">LOW</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="SignalStrength.MEDIUM">
<td><h3 id="SignalStrength.MEDIUM" class="add-link hide-from-toc">MEDIUM</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="SignalStrength.HIGH">
<td><h3 id="SignalStrength.HIGH" class="add-link hide-from-toc">HIGH</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="SignalStrength.VERY_HIGH">
<td><h3 id="SignalStrength.VERY_HIGH" class="add-link hide-from-toc">VERY_HIGH</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### NetworkInformation  {#NetworkInformation data-text="NetworkInformation"}


*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=36)*
<p>Network information for the Audio Gateway. Typically this represents
information regarding the state of connectivity to a telephony network.</p>
<p>All fields are optional. When returned from
<code>PeerHandler.WatchNetworkInformation</code>, omitted fields leave previously
reported values unchanged.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NetworkInformation.service_available">
<td><h3 id="NetworkInformation.service_available" class="add-link hide-from-toc">1</h3></td>
            <td><code>service_available</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Report the status of registration with the network. See HFP v1.8,
Section 4.4.</p>
</td>
        </tr>
        <tr id="NetworkInformation.signal_strength">
<td><h3 id="NetworkInformation.signal_strength" class="add-link hide-from-toc">2</h3></td>
            <td><code>signal_strength</code></td>
            <td>
                <code><a class='link' href='#SignalStrength'>SignalStrength</a></code>
            </td>
            <td><p>Report the signal strength of the connection to the network. See
HFP v1.8, Section 4.5.</p>
</td>
        </tr>
        <tr id="NetworkInformation.roaming">
<td><h3 id="NetworkInformation.roaming" class="add-link hide-from-toc">3</h3></td>
            <td><code>roaming</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Report the roaming status of the connection to the network. See
HFP v1.8, Section 4.6.</p>
</td>
        </tr>
</table>

### NextCall [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NextCall data-text="NextCall"}


*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=319)*
<p>Information for the next call reported by a Peer Handler.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NextCall.call">
<td><h3 id="NextCall.call" class="add-link hide-from-toc">1</h3></td>
            <td><code>call</code></td>
            <td>
                <code>client_end:<a class='link' href='#Call'>Call</a></code>
            </td>
            <td><p>Channel for this call.
This field is required.</p>
</td>
        </tr>
        <tr id="NextCall.remote">
<td><h3 id="NextCall.remote" class="add-link hide-from-toc">2</h3></td>
            <td><code>remote</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td><p>The Number of the remote party on the call.
This field is required.</p>
</td>
        </tr>
        <tr id="NextCall.state">
<td><h3 id="NextCall.state" class="add-link hide-from-toc">3</h3></td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#CallState'>CallState</a></code>
            </td>
            <td><p>State of the call when it is reported by the Peer Handler.
This field is required.</p>
</td>
        </tr>
        <tr id="NextCall.direction">
<td><h3 id="NextCall.direction" class="add-link hide-from-toc">4</h3></td>
            <td><code>direction</code></td>
            <td>
                <code><a class='link' href='#CallDirection'>CallDirection</a></code>
            </td>
            <td><p>Direction of the call's initiation. See <code>CallDirection</code> documentation
for more information.
This field is required.</p>
</td>
        </tr>
</table>


## **UNIONS**

### CallAction [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CallAction data-text="CallAction"}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=52)*
<p>A request to initiate an outgoing call (by number, phone book memory
location, or redialing the last number) or to transfer an active call to the
Hands-Free device.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CallAction.dial_from_number">
<td><h3 id="CallAction.dial_from_number" class="add-link hide-from-toc">1</h3></td>
            <td><code>dial_from_number</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td><p>A complete number to be dialed by the call handler service. See HFP v1.8
Section 4.18.</p>
</td>
        </tr>
        <tr id="CallAction.dial_from_location">
<td><h3 id="CallAction.dial_from_location" class="add-link hide-from-toc">2</h3></td>
            <td><code>dial_from_location</code></td>
            <td>
                <code><a class='link' href='#Memory'>Memory</a></code>
            </td>
            <td><p>A phone book memory location from which a number to be dialed should be
looked up. See HFP v1.8 Section 4.19.</p>
</td>
        </tr>
        <tr id="CallAction.redial_last">
<td><h3 id="CallAction.redial_last" class="add-link hide-from-toc">3</h3></td>
            <td><code>redial_last</code></td>
            <td>
                <code><a class='link' href='#RedialLast'>RedialLast</a></code>
            </td>
            <td><p>The call handler service should dial the last used number. See HFP v1.8
Section 4.20.</p>
</td>
        </tr>
        <tr id="CallAction.transfer_active">
<td><h3 id="CallAction.transfer_active" class="add-link hide-from-toc">4</h3></td>
            <td><code>transfer_active</code></td>
            <td>
                <code><a class='link' href='#TransferActive'>TransferActive</a></code>
            </td>
            <td><p>Request to transfer an active call to the headset rather than initiating
a new outgoing call. A call must already be in progress on the Audio
Gateway in order for a transfer of audio to the Hands-Free device to take
place. See HFP v1.8 Section 4.16.</p>
</td>
        </tr>
</table>

### Call_SendDtmfCode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Call_SendDtmfCode_Result data-text="Call_SendDtmfCode_Result"}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=415)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Call_SendDtmfCode_Result.response">
<td><h3 id="Call_SendDtmfCode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Call_SendDtmfCode_Response'>Call_SendDtmfCode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Call_SendDtmfCode_Result.err">
<td><h3 id="Call_SendDtmfCode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### HandsFree_WatchPeerConnected_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandsFree_WatchPeerConnected_Result data-text="HandsFree_WatchPeerConnected_Result"}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=129)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="HandsFree_WatchPeerConnected_Result.response">
<td><h3 id="HandsFree_WatchPeerConnected_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#HandsFree_WatchPeerConnected_Response'>HandsFree_WatchPeerConnected_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="HandsFree_WatchPeerConnected_Result.err">
<td><h3 id="HandsFree_WatchPeerConnected_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PeerHandler_RequestOutgoingCall_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PeerHandler_RequestOutgoingCall_Result data-text="PeerHandler_RequestOutgoingCall_Result"}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=180)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PeerHandler_RequestOutgoingCall_Result.response">
<td><h3 id="PeerHandler_RequestOutgoingCall_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerHandler_RequestOutgoingCall_Response'>PeerHandler_RequestOutgoingCall_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PeerHandler_RequestOutgoingCall_Result.err">
<td><h3 id="PeerHandler_RequestOutgoingCall_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PeerHandler_SetNrecMode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PeerHandler_SetNrecMode_Result data-text="PeerHandler_SetNrecMode_Result"}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=204)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PeerHandler_SetNrecMode_Result.response">
<td><h3 id="PeerHandler_SetNrecMode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerHandler_SetNrecMode_Response'>PeerHandler_SetNrecMode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PeerHandler_SetNrecMode_Result.err">
<td><h3 id="PeerHandler_SetNrecMode_Result.err" class="add-link hide-from-toc">2</h3></td>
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
        <tr id="MAX_PICONET_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=10">MAX_PICONET_SIZE</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Memory">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=74">Memory</a></td>
            <td>
                <code>string</code>[<code>256</code>]</td>
            <td><p>Represents a specific phone book memory location.</p>
</td>
        </tr>
        <tr id="Number">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=71">Number</a></td>
            <td>
                <code>string</code>[<code>256</code>]</td>
            <td><p>Represents a text string of V.250 dialing digits.
See TS 127.007v06.08.00, Section 6.2 for more information.</p>
</td>
        </tr>
</table>
