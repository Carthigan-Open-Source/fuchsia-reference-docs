[TOC]

# fuchsia.bluetooth.hfp


## **PROTOCOLS**

## Call {#Call}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=287)*

<p>Controls the lifecycle of a call that has been routed through a headset.</p>

### RequestActive {#fuchsia.bluetooth.hfp/Call.RequestActive}

<p>Request that the Call be set to the ONGOING_ACTIVE CallState.
This has the side effect of placing all other Calls that are routed to
this peer in the ONGOING_HELD call state if it succeeds.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### RequestHold {#fuchsia.bluetooth.hfp/Call.RequestHold}

<p>Request that the Call be set to the ONGOING_HELD CallState</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### RequestTerminate {#fuchsia.bluetooth.hfp/Call.RequestTerminate}

<p>Request that the Call be TERMINATED.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### RequestTransferAudio {#fuchsia.bluetooth.hfp/Call.RequestTransferAudio}

<p>Request that the Call's audio be transfered to the Audio Gateway and
the call state set to TRANSFERRED_TO_AG.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SendDtmfCode {#fuchsia.bluetooth.hfp/Call.SendDtmfCode}

<p>Send a code that the call service should transmit to its network
connection. The request returns after the code has been transmitted to
the network.</p>
<p>Can return an error if the call service failed to transmit the code to
the network.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#DtmfCode'>DtmfCode</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Call_SendDtmfCode_Result'>Call_SendDtmfCode_Result</a></code>
            </td>
        </tr></table>

### WatchState {#fuchsia.bluetooth.hfp/Call.WatchState}

<p>A hanging get method for call state. See the <code>CallState</code> documentation
for information on possible states.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#CallState'>CallState</a></code>
            </td>
        </tr></table>

## CallManager {#CallManager}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=92)*


### WatchForPeer {#fuchsia.bluetooth.hfp/CallManager.WatchForPeer}

<p>Wait for a peer that supports the HFP Hands-Free role to connect to the
Bluetooth subsystem.</p>
<p>Returns the unique <code>id</code> associated with the peer and the <code>handle</code> that
the call manager should use to handle a peer. If the call manager does
not intend to handle a given peer, it must close the handle with a
<code>ZX_ERR_UNAVAILABLE</code> epitaph.</p>
<p>There can only be one outstanding <code>WatchForPeer</code> request at a time. The
channel will be closed with a <code>ZX_ERR_BAD_STATE</code> epitaph if additional
requests are made while one is already outstanding.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr><tr>
            <td><code>handle</code></td>
            <td>
                <code>request&lt;<a class='link' href='#PeerHandler'>PeerHandler</a>&gt;</code>
            </td>
        </tr></table>

## HeadsetGain {#HeadsetGain}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=197)*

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

### SetMicrophoneGain {#fuchsia.bluetooth.hfp/HeadsetGain.SetMicrophoneGain}

<p>Make a request to the Headset to set the microphone gain to <code>requested</code>.</p>
<p><code>requested</code> must be in the range [0-15] inclusive. Any values outside of
this range will result in the channel closing with a
<code>ZX_ERR_INVALID_ARGUMENT</code> epitaph.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>



### SetSpeakerGain {#fuchsia.bluetooth.hfp/HeadsetGain.SetSpeakerGain}

<p>Make a request to the headset to set the speaker gain to <code>requested</code>.</p>
<p><code>requested</code> must be in the range [0-15] inclusive. Any values outside of
this range will result in the channel closing with a
<code>ZX_ERR_INVALID_ARGUMENT</code> epitaph.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>



### WatchMicrophoneGain {#fuchsia.bluetooth.hfp/HeadsetGain.WatchMicrophoneGain}

<p>Hanging get to watch for updates to the headset microphone gain. Responses
represent the current gain value that is set.</p>
<p>The returned <code>gain</code> value will always be in the range [0-15] inclusive.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>gain</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### WatchSpeakerGain {#fuchsia.bluetooth.hfp/HeadsetGain.WatchSpeakerGain}

<p>Hanging get to watch for updates to the headset speaker gain. Responses
represent the current gain value that is set.</p>
<p>The returned <code>gain</code> value will always be in the range [0-15] inclusive.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>gain</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

## Hfp {#Hfp}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=79)*


### Register {#fuchsia.bluetooth.hfp/Hfp.Register}

<p>Register as the call manager for this device.</p>
<p><code>network</code> represents the current available network information,
to be provided to headsets. All fields in <code>network</code> must be populated.</p>
<p>There can only be one call manager registered at a time. If one is
registered at the time a call to <code>Register</code> is made, the newer
CallManager channel will be closed with a <code>ZX_ERR_ALREADY_BOUND</code>
epitaph.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>manager</code></td>
            <td>
                <code>request&lt;<a class='link' href='#CallManager'>CallManager</a>&gt;</code>
            </td>
        </tr></table>



## PeerHandler {#PeerHandler}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=114)*

<p>The Call Service will serve a call handler protocol for each connected
headset that it chooses to manage calls through.</p>
<p>If the peer handler is closed by either channel endpoint, all protocols
associated with this peer handler are closed. This includes any Call,
and HeadsetGain protocols. Channels closed by a server end will include an
epitaph <code>ZX_ERR_HANDLE_CLOSED</code> in this situation.</p>

### GainControl {#fuchsia.bluetooth.hfp/PeerHandler.GainControl}

<p>Tear off protocol for Headset Gain.</p>
<p>Only one HeadsetGain protocol can be active for a PeerHandler protocol
at any given time. Older HeadsetGain protocols are given preference. If
a HeadsetGain protocol is active when a new GainControl request is made,
the new HeadsetGain protocol will be closed immediately.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>control</code></td>
            <td>
                <code><a class='link' href='#HeadsetGain'>HeadsetGain</a></code>
            </td>
        </tr></table>



### InitiateOutgoingCall {#fuchsia.bluetooth.hfp/PeerHandler.InitiateOutgoingCall}

<p>Used to request an outgoing call be initiated by the call service.
<code>InitiateOutgoingCall</code> will complete after the outgoing call has been
initiated and the corrisponding <code>Call</code> protocol has been provided to the
client via the <code>WaitForCall</code> hanging get.
An error is returned if the call could not be placed as requested.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#CallAction'>CallAction</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerHandler_InitiateOutgoingCall_Result'>PeerHandler_InitiateOutgoingCall_Result</a></code>
            </td>
        </tr></table>

### QueryOperator {#fuchsia.bluetooth.hfp/PeerHandler.QueryOperator}

<p>Request the name of the network operator for the call service. A null
value is returned if there is no operator name available.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>operator</code></td>
            <td>
                <code>string[16]?</code>
            </td>
        </tr></table>

### ReportHeadsetBatteryLevel {#fuchsia.bluetooth.hfp/PeerHandler.ReportHeadsetBatteryLevel}

<p>Headset battery level from 0 ~ 100
See https://www.bluetooth.com/specifications/assigned-numbers/hands-free-profile/</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>level</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>



### SetNrecMode {#fuchsia.bluetooth.hfp/PeerHandler.SetNrecMode}

<p>Request by the HF to enable or disable the Noise Reduction/Echo Cancellation
functionality on the AG based on the <code>enabled</code> boolean.
A <code>ZX_ERR_NOT_SUPPORTED</code> error is returned if Noice Reduction/Echo
Cancellation is not supported by the device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerHandler_SetNrecMode_Result'>PeerHandler_SetNrecMode_Result</a></code>
            </td>
        </tr></table>

### SubscriberNumberInformation {#fuchsia.bluetooth.hfp/PeerHandler.SubscriberNumberInformation}

<p>Request subscriber numbers from the call manager. There can be zero
or more numbers returned. Sending more than 128 numbers is not supported
at this time.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>numbers</code></td>
            <td>
                <code>vector&lt;string&gt;[128]</code>
            </td>
        </tr></table>

### WaitForCall {#fuchsia.bluetooth.hfp/PeerHandler.WaitForCall}

<p>Hanging get which returns when a new call is initiated by the call
service or an ongoing call is transferred to the headset.
WaitForCall returns a <code>Call</code> client end rather than passing in
a <code>request&lt;Call&gt;</code> server end so that <code>InitiateOutgoingCall</code> can be
called before or after <code>WaitForCall</code>.
<code>remote</code> is returned to identify the remote party by Number.
<code>state</code> is returned so that the Hands Free device can be notified
immediately without waiting for another FIDL response.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>call</code></td>
            <td>
                <code><a class='link' href='#Call'>Call</a></code>
            </td>
        </tr><tr>
            <td><code>remote</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
        </tr><tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#CallState'>CallState</a></code>
            </td>
        </tr></table>

### WatchNetworkInformation {#fuchsia.bluetooth.hfp/PeerHandler.WatchNetworkInformation}

<p>Hanging get to provide the Hfp service with an <code>update</code> on the
<code>NetworkInformation</code>. Any fields in <code>update</code> that are not present will
be treated as unmodified by the update.</p>
<p>The call service <em>should</em> provide a fully populated <code>update</code> when it is
called for the first time.</p>
<p>The most up-to-date <code>NetworkInformation</code> is used during the connection
initialization process of the peer, and updates are propagated to the
peer if it supports AG Indicators.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>update</code></td>
            <td>
                <code><a class='link' href='#NetworkInformation'>NetworkInformation</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Call_SendDtmfCode_Response {#Call_SendDtmfCode_Response}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=313)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerHandler_InitiateOutgoingCall_Response {#PeerHandler_InitiateOutgoingCall_Response}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=142)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PeerHandler_SetNrecMode_Response {#PeerHandler_SetNrecMode_Response}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=159)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RedialLast {#RedialLast}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=13)*

<p>Represents the action of redialing the last dialed number.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TransferActive {#TransferActive}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=17)*

<p>Represents the action of transferring an active call to the Headset.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### CallState {#CallState}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=226)*

<p>Represents the valid states of a call.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CallState.OUTGOING_DIALING">
            <td><code>OUTGOING_DIALING</code></td>
            <td><code>1</code></td>
            <td><p>There is a callsetup procedure in progress for an outgoing call.
This state should not be set by the Call protocol client.
It is the initial state of an unanswered outgoing call.</p>
</td>
        </tr><tr id="CallState.OUTGOING_ALERTING">
            <td><code>OUTGOING_ALERTING</code></td>
            <td><code>2</code></td>
            <td><p>There is a callsetup procedure in progress for an outgoing call and the
remote party has been alerted to the callsetup. This state is an
optional transition from OUTGOING_DIALING.</p>
</td>
        </tr><tr id="CallState.INCOMING_RINGING">
            <td><code>INCOMING_RINGING</code></td>
            <td><code>3</code></td>
            <td><p>There is a callsetup procedure in progress for an incoming call.</p>
</td>
        </tr><tr id="CallState.INCOMING_WAITING">
            <td><code>INCOMING_WAITING</code></td>
            <td><code>4</code></td>
            <td><p>There is a callsetup procedure in progress for an incoming call.</p>
</td>
        </tr><tr id="CallState.ONGOING_HELD">
            <td><code>ONGOING_HELD</code></td>
            <td><code>5</code></td>
            <td><p>A call is in progress but another call is active.</p>
</td>
        </tr><tr id="CallState.ONGOING_ACTIVE">
            <td><code>ONGOING_ACTIVE</code></td>
            <td><code>6</code></td>
            <td><p>A call is active.</p>
</td>
        </tr><tr id="CallState.TERMINATED">
            <td><code>TERMINATED</code></td>
            <td><code>7</code></td>
            <td><p>The call has been termianted.</p>
</td>
        </tr><tr id="CallState.TRANSFERRED_TO_AG">
            <td><code>TRANSFERRED_TO_AG</code></td>
            <td><code>8</code></td>
            <td><p>The call has been transferred to the AG, after which the HF is no longer
tracking its state.</p>
</td>
        </tr></table>

### DtmfCode {#DtmfCode}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=251)*

<p>Dual-tone multi-frequency signaling codes.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DtmfCode.ONE">
            <td><code>ONE</code></td>
            <td><code>1</code></td>
            <td><p>Represented by ASCII &quot;1&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.TWO">
            <td><code>TWO</code></td>
            <td><code>2</code></td>
            <td><p>Represented by ASCII &quot;2&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.THREE">
            <td><code>THREE</code></td>
            <td><code>3</code></td>
            <td><p>Represented by ASCII &quot;3&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.FOUR">
            <td><code>FOUR</code></td>
            <td><code>4</code></td>
            <td><p>Represented by ASCII &quot;4&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.FIVE">
            <td><code>FIVE</code></td>
            <td><code>5</code></td>
            <td><p>Represented by ASCII &quot;5&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.SIX">
            <td><code>SIX</code></td>
            <td><code>6</code></td>
            <td><p>Represented by ASCII &quot;6&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.SEVEN">
            <td><code>SEVEN</code></td>
            <td><code>7</code></td>
            <td><p>Represented by ASCII &quot;7&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.EIGHT">
            <td><code>EIGHT</code></td>
            <td><code>8</code></td>
            <td><p>Represented by ASCII &quot;8&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.NINE">
            <td><code>NINE</code></td>
            <td><code>9</code></td>
            <td><p>Represented by ASCII &quot;9&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.NUMBER_SIGN">
            <td><code>NUMBER_SIGN</code></td>
            <td><code>10</code></td>
            <td><p>Represented by ASCII &quot;#&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.ZERO">
            <td><code>ZERO</code></td>
            <td><code>11</code></td>
            <td><p>Represented by ASCII &quot;0&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.ASTERISK">
            <td><code>ASTERISK</code></td>
            <td><code>12</code></td>
            <td><p>Represented by ASCII &quot;*&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.A">
            <td><code>A</code></td>
            <td><code>13</code></td>
            <td><p>Represented by ASCII &quot;A&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.B">
            <td><code>B</code></td>
            <td><code>14</code></td>
            <td><p>Represented by ASCII &quot;B&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.C">
            <td><code>C</code></td>
            <td><code>15</code></td>
            <td><p>Represented by ASCII &quot;C&quot; in AT commands.</p>
</td>
        </tr><tr id="DtmfCode.D">
            <td><code>D</code></td>
            <td><code>16</code></td>
            <td><p>Represented by ASCII &quot;D&quot; in AT commands.</p>
</td>
        </tr></table>

### SignalStrength {#SignalStrength}
Type: <code>int8</code>

*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=22)*

<p>Represents the signal strength of a connection between the Audio Gateway and
a network.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SignalStrength.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="SignalStrength.VERY_LOW">
            <td><code>VERY_LOW</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="SignalStrength.LOW">
            <td><code>LOW</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="SignalStrength.MEDIUM">
            <td><code>MEDIUM</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="SignalStrength.HIGH">
            <td><code>HIGH</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="SignalStrength.VERY_HIGH">
            <td><code>VERY_HIGH</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### NetworkInformation {#NetworkInformation}


*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=33)*

<p>Network information for the Audio Gateway. Typically this represents
information regarding the state of connectivity to a telephony network.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="NetworkInformation.service_available">
            <td>1</td>
            <td><code>service_available</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Report the status of registration with the network. See HFP v1.8,
Section 4.4</p>
</td>
        </tr><tr id="NetworkInformation.signal_strength">
            <td>2</td>
            <td><code>signal_strength</code></td>
            <td>
                <code><a class='link' href='#SignalStrength'>SignalStrength</a></code>
            </td>
            <td><p>Report the signal strength of the connection to the network. See
the HFP v1.8, Section 4.5.</p>
</td>
        </tr><tr id="NetworkInformation.roaming">
            <td>3</td>
            <td><code>roaming</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Report the roaming status of the connection to the network. See
HFP v1.8, Section 4.6</p>
</td>
        </tr></table>

### Peer {#Peer}


*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=71)*

<p>Represents a Bluetooth peer device with HFP support.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Peer.id">
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td><p>Unique ID assigned to this peer.</p>
</td>
        </tr><tr id="Peer.handle">
            <td>2</td>
            <td><code>handle</code></td>
            <td>
                <code>request&lt;<a class='link' href='#PeerHandler'>PeerHandler</a>&gt;</code>
            </td>
            <td><p>Handle to the protocol for this individual peer.</p>
</td>
        </tr></table>



## **UNIONS**

### CallAction {#CallAction}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=46)*

<p>A command from the HF with a value representing what number to dial.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="CallAction.dial_from_number">
            <td><code>dial_from_number</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td><p>A complete number to be dialed by the call handler service. See HFP v1.8
Section 4.18.</p>
</td>
        </tr><tr id="CallAction.dial_from_location">
            <td><code>dial_from_location</code></td>
            <td>
                <code><a class='link' href='#Memory'>Memory</a></code>
            </td>
            <td><p>A phone book memory location from which a number to be dialed should be
looked up. See HFP v1.8 Section 4.19.</p>
</td>
        </tr><tr id="CallAction.redial_last">
            <td><code>redial_last</code></td>
            <td>
                <code><a class='link' href='#RedialLast'>RedialLast</a></code>
            </td>
            <td><p>The call handler service should dial the last used number. See HFP v1.8
Section 4.20.</p>
</td>
        </tr><tr id="CallAction.transfer_active">
            <td><code>transfer_active</code></td>
            <td>
                <code><a class='link' href='#TransferActive'>TransferActive</a></code>
            </td>
            <td><p>Request to transfer an active call to the headset rather than initiating
a new outgoing call. A call must already be in progress on the Audio
Gateway in order for a transfer of audio to the Handsfree device to take
place. See HFP v1.8 Section 4.16.</p>
</td>
        </tr></table>

### Call_SendDtmfCode_Result {#Call_SendDtmfCode_Result}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=313)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Call_SendDtmfCode_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Call_SendDtmfCode_Response'>Call_SendDtmfCode_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Call_SendDtmfCode_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerHandler_InitiateOutgoingCall_Result {#PeerHandler_InitiateOutgoingCall_Result}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=142)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerHandler_InitiateOutgoingCall_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerHandler_InitiateOutgoingCall_Response'>PeerHandler_InitiateOutgoingCall_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerHandler_InitiateOutgoingCall_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### PeerHandler_SetNrecMode_Result {#PeerHandler_SetNrecMode_Result}
*Defined in [fuchsia.bluetooth.hfp/hfp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=159)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PeerHandler_SetNrecMode_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerHandler_SetNrecMode_Response'>PeerHandler_SetNrecMode_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PeerHandler_SetNrecMode_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_PICONET_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=10">MAX_PICONET_SIZE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Memory">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=68">Memory</a></td>
            <td>
                <code>string</code>[<code>256</code>]</td>
            <td><p>Represents a specific phone book memory location</p>
</td>
        </tr><tr id="Number">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp/hfp.fidl;l=65">Number</a></td>
            <td>
                <code>string</code>[<code>256</code>]</td>
            <td><p>Represents a Binary-Coded Decimal (BCD) Number as specified in TS 124.008
10.5.4.7</p>
</td>
        </tr></table>

