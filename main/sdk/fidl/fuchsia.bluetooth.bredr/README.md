<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.bluetooth.bredr

<p>Libraries for advertising, searching for, and connecting to BR/EDR Bluetooth profiles.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>


## **PROTOCOLS**

## AudioDirectionExt {#AudioDirectionExt}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=85)*
<p>Audio Priority Direction extension. Used to put the channel in a mode where A2DP packets are
prioritized over other packets in the source or sink direction.</p>


### SetPriority {#AudioDirectionExt.SetPriority}




#### Request {#AudioDirectionExt.SetPriority_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>priority</code></td>
            <td>
                <code><a class='link' href='#A2dpDirectionPriority'>A2dpDirectionPriority</a></code>
            </td>
        </tr>
</table>


#### Response {#AudioDirectionExt.SetPriority_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AudioDirectionExt_SetPriority_Result'>AudioDirectionExt_SetPriority_Result</a></code>
            </td>
        </tr>
</table>

## AudioOffloadController {#AudioOffloadController}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=183)*
<p>Protocol representing the controller actively encoding offloaded audio to or from this channel.
Closing the protocol will stop the encoding, which can also be done using the Stop() if
synchronization is required. If the controller fails to start audio offloading, an epitaph will
be sent when this is closed.</p>
<p>This channel will be closed with a <code>ZX_ERR_NOT_SUPPORTED</code> epitaph if the audio offload
configuration for the controller is not supported.</p>
<p>This channel will be closed with a <code>ZX_ERR_UNAVAILABLE</code> epitaph if the controller sends an
error.</p>
<p>This channel will be closed with a <code>ZX_ERR_ALREADY_BOUND</code> epitaph if audio offloading starting
or stopping is already in progress/complete on another channel.</p>
<p>This channel will be closed with a <code>ZX_ERR_INTERNAL</code> epitaph if commands are issued when audio
offloading is not started.</p>


### OnStarted {#AudioOffloadController.OnStarted}

<p>Sent from the server when the audio offloading is started successfully.
Only sent once per protocol.</p>




#### Response {#AudioOffloadController.OnStarted_Response}

&lt;EMPTY&gt;

### Stop {#AudioOffloadController.Stop}

<p>Request the audio offloading be stopped.
This call will be responded to before the protocol is closed on the server side.</p>



#### Request {#AudioOffloadController.Stop_Request}

&lt;EMPTY&gt;


#### Response {#AudioOffloadController.Stop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AudioOffloadController_Stop_Result'>AudioOffloadController_Stop_Result</a></code>
            </td>
        </tr>
</table>

## AudioOffloadExt {#AudioOffloadExt}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=194)*
<p>Audio Offload Extension. Used to retrieve offloading capability and supported features.</p>


### GetSupportedFeatures {#AudioOffloadExt.GetSupportedFeatures}

<p>Returns the vendor features supported on this chipset</p>



#### Request {#AudioOffloadExt.GetSupportedFeatures_Request}

&lt;EMPTY&gt;


#### Response {#AudioOffloadExt.GetSupportedFeatures_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AudioOffloadExt_GetSupportedFeatures_Result'>AudioOffloadExt_GetSupportedFeatures_Result</a></code>
            </td>
        </tr>
</table>

### StartAudioOffload {#AudioOffloadExt.StartAudioOffload}

<p>Begin the audio encoding hardware offloading process</p>



#### Request {#AudioOffloadExt.StartAudioOffload_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#AudioOffloadConfiguration'>AudioOffloadConfiguration</a></code>
            </td>
        </tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#AudioOffloadController'>AudioOffloadController</a></code>
            </td>
        </tr>
</table>


## ConnectionReceiver {#ConnectionReceiver}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=210)*
<p>Represents a service which is registered by this profile. Closing this protocol will remove the
service registration.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 27</span></div>


### Connected {#ConnectionReceiver.Connected}

<p>Called when a peer connects to this service.  The channel connected is delivered
with parameters in <code>channel</code>.
<code>protocol</code> will contain a protocol list up to the point connected (for example, if
L2CAP is connected, it will contain the L2CAP protocol and specify the PSM connected)</p>



#### Request {#ConnectionReceiver.Connected_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#Channel'>Channel</a></code>
            </td>
        </tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolDescriptorList'>ProtocolDescriptorList</a></code>
            </td>
        </tr>
</table>


### OnRevoke {#ConnectionReceiver.OnRevoke}

<p>An event produced by a FIDL server to signal that the registered service should be revoked
and removed from the Service Discovery Protocol database.
It is expected that this protocol will be subsequently closed after issuing this event.</p>




#### Response {#ConnectionReceiver.OnRevoke_Response}

&lt;EMPTY&gt;

## ConnectionReceiver2 {#ConnectionReceiver2}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=230)*
<p>Represents a service which is registered by this profile. Closing this protocol will remove the
service registration.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>


### Connected {#ConnectionReceiver2.Connected}

<p>Called when a peer connects to this service.  The channel connected is delivered
with parameters in <code>channel</code>.
<code>protocol</code> will contain a protocol list up to the point connected (for example, if
L2CAP is connected, it will contain the L2CAP protocol and specify the PSM connected)</p>



#### Request {#ConnectionReceiver2.Connected_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConnectionReceiver2ConnectedRequest'>ConnectionReceiver2ConnectedRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#ConnectionReceiver2.Connected_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConnectionReceiver2_Connected_Result'>ConnectionReceiver2_Connected_Result</a></code>
            </td>
        </tr>
</table>

### OnRevoke {#ConnectionReceiver2.OnRevoke}

<p>Signals that the registered service should be revoked and removed from
the Service Discovery Protocol database. When the protocol is closed, the service
has been removed.</p>




#### Response {#ConnectionReceiver2.OnRevoke_Response}

&lt;EMPTY&gt;

## L2capParametersExt {#L2capParametersExt}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=92)*
<p>L2CAP Parameters Extension. Used to configure L2CAP channel parameters on an open channel.</p>


### RequestParameters {#L2capParametersExt.RequestParameters}

<p>Request a L2CAP channel parameter update. <code>request</code> indicates the
desired parameters, and <code>new</code> indicates the new parameters
(which may differ from the requested parameters if they are
rejected/modified).
Currently only the following parameters can be changed:</p>
<ul>
<li>flush_timeout</li>
</ul>



#### Request {#L2capParametersExt.RequestParameters_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#ChannelParameters'>ChannelParameters</a></code>
            </td>
        </tr>
</table>


#### Response {#L2capParametersExt.RequestParameters_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#L2capParametersExt_RequestParameters_Result'>L2capParametersExt_RequestParameters_Result</a></code>
            </td>
        </tr>
</table>

## Profile {#Profile}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=276)*
<p>Service provides Bluetooth BR/EDR profiles a way to register a service definition, making a
profile discoverable by peers. Registered services can receive L2CAP connections made to the
advertised records, and can open new connections on peers.</p>


### Advertise {#Profile.Advertise}

<p>Register a set of services.</p>
<p>These services will be discoverable via Service Discovery Protocol server.
All services advertising the same channel must be added at once - if services are already
registered on any channel advertised, registration will fail, the receiver will be closed
with ZX_ERR_ALREADY_BOUND and an error will be returned.
The ConnectionReceiver will get calls for connections to the channels included in the
<code>protocol_descriptor</code> or <code>alternative_protocol_descriptors</code> in the services advertised.
The receiver will be closed if there are any errors advertising.</p>
<p>PSMs that have been pre-registered with <a class='link' href='../fuchsia.bluetooth.bredr/'>fuchsia.bluetooth.bredr</a>/<a class='link' href='../fuchsia.bluetooth.bredr/#Profile.ClaimSharedPsm'>Profile.ClaimSharedPsm</a>
may be referenced by multiple advertisements for the <code>Profile</code> instance. Inbound
connections on those PSMs are handled with the options and receiver registered there
instead.</p>
<p>The <code>ConnectionReceiver::OnRevoke</code> event can be used to synchronize revoking the
advertisement, if necessary. Closing the <code>ConnectionReceiver</code> protocol will also stop
advertising these services.</p>
<p>If the advertisement cannot be made for any reason, an error of <code>INVALID_ARGUMENTS</code>
will be returned and the receiver will be closed with a suitable epitaph.
Returns the set of services that are registered via the Service Discovery Protocol
server. The returned services may differ from the input <code>services</code> if any L2CAP protocol
descriptors request <code>PSM_DYNAMIC</code>. In this case, the <code>Profile</code> server shall assign a valid
PSM and include this value in the returned services.</p>



#### Request {#Profile.Advertise_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProfileAdvertiseRequest'>ProfileAdvertiseRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Profile.Advertise_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Profile_Advertise_Result'>Profile_Advertise_Result</a></code>
            </td>
        </tr>
</table>

### ClaimSharedPsm {#Profile.ClaimSharedPsm}

<p>Claim exclusive L2CAP ownership of a fixed PSM (such as <code>PSM_RFCOMM</code>) without registering
an SDP record.</p>
<p>While claimed, <code>Advertise</code> calls on this same <code>Profile</code> connection may reference <code>psm</code> in
their SDP records without colliding; inbound connections on <code>psm</code> route to <code>receiver</code> using
<code>parameters</code> rather than <code>Advertise.parameters</code>. Other <code>Profile</code> connections advertising
<code>psm</code> still fail with <code>ALREADY_BOUND</code>.</p>
<p>Closing <code>receiver</code>, closing <code>Profile</code>, or sending <code>ConnectionReceiver2.OnRevoke</code> releases
the claim without closing open channels or blocking re-claim from this connection's SDP
records. On error, <code>receiver</code> is closed and one of the following statuses is returned:</p>
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code>: Missing <code>psm</code>/<code>receiver</code>, invalid or dynamic-range <code>psm</code>
(<code>0x1001..=0xFEFF</code> or <code>PSM_DYNAMIC</code>), or invalid <code>parameters</code>.</li>
<li><code>ZX_ERR_ALREADY_BOUND</code>: <code>psm</code> is reserved (e.g. <code>PSM_SDP</code>), already claimed, or bound by
an active <code>Advertise</code>.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: Not supported by this server.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>



#### Request {#Profile.ClaimSharedPsm_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProfileClaimSharedPsmRequest'>ProfileClaimSharedPsmRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Profile.ClaimSharedPsm_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Profile_ClaimSharedPsm_Result'>Profile_ClaimSharedPsm_Result</a></code>
            </td>
        </tr>
</table>

### Connect {#Profile.Connect}

<p>Connect an L2CAP or RFCOMM channel to the connected peer identified by <code>peer_id</code> using the
desired <code>connection</code> parameters listed. Dynamic PSMs can be specified in <code>connection</code>.</p>
<p>Returns the channel connected once established, or an error code if the channel could not
be connected.</p>



#### Request {#Profile.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>connection</code></td>
            <td>
                <code><a class='link' href='#ConnectParameters'>ConnectParameters</a></code>
            </td>
        </tr>
</table>


#### Response {#Profile.Connect_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Profile_Connect_Result'>Profile_Connect_Result</a></code>
            </td>
        </tr>
</table>

### ConnectSco {#Profile.ConnectSco}

<p>Attempt to establish a synchronous connection to <code>peer_id</code> configured
using <code>params</code>.</p>
<p>If <code>initiator</code> is true, a connection request will be sent. Only 1
parameter may be specified.</p>
<p>If <code>initiator</code> is false, the host will attempt to accept the next
connection request using the parameters given in order. The parameters
will be tried in order until either a connection is successful, all
parameters have been rejected (<code>ScoErrorCode.PARAMETERS_REJECTED</code>), or
the procedure is canceled.</p>
<p>The result of the connection attempt and the parameters used for the
connection will be returned with <code>connection</code>.  Dropping <code>connection</code> will
cancel the request.</p>



#### Request {#Profile.ConnectSco_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProfileConnectScoRequest'>ProfileConnectScoRequest</a></code>
            </td>
        </tr>
</table>


### Search {#Profile.Search}

<p>Register a search for services on newly connected peers. The SearchResults protocol will be
used to report results for this search.
Only one of <code>service_uuid</code> or <code>full_uuid</code> must be present. Any service result with a service
matching the specified UUID will be returned with the additional attributes in <code>attr_ids</code>.
If both <code>service_uuid</code> and <code>full_uuid</code> are present, then <code>ZX_ERR_INVALID_ARGS</code> will be
returned.
If <code>attr_ids</code> is empty or omitted, all attributes will be requested. The additional
attribute BLUETOOTH_PROTOCOL_DESCRIPTOR_LIST is always requested. See the Bluetooth
Spec v5.2, Vol 3, Part B, Section 5) and relevant profile specification documents.</p>



#### Request {#Profile.Search_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProfileSearchRequest'>ProfileSearchRequest</a></code>
            </td>
        </tr>
</table>


## ScoConnection {#ScoConnection}
*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=110)*
<p>A SCO connection. The connection is pending until the <code>OnConnectionComplete</code> event is sent,
which will always arrive first. If the connection fails, the protocol will be closed after the
error is delivered. If methods are called before the <code>OnConnectionComplete</code> event, they will
fail, the protocol will be closed, and any connection will be dropped.</p>


### OnConnectionComplete {#ScoConnection.OnConnectionComplete}

<p>Called upon successful connection establishment or failure.</p>




#### Response {#ScoConnection.OnConnectionComplete_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScoConnectionOnConnectionCompleteRequest'>ScoConnectionOnConnectionCompleteRequest</a></code>
            </td>
        </tr>
</table>

### Read {#ScoConnection.Read}

<p>Read the next inbound SCO payload.
Hangs until new data is received.
Only one Read request may be pending at a time. Additional requests will result in protocol
closure.</p>



#### Request {#ScoConnection.Read_Request}

&lt;EMPTY&gt;


#### Response {#ScoConnection.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScoConnection_Read_Result'>ScoConnection_Read_Result</a></code>
            </td>
        </tr>
</table>

### RequestDisconnect {#ScoConnection.RequestDisconnect}

<p>Request disconnect of the current connection. The server is expected to close the
protocol once the underlying connection is disconnected. This can be used to order
events to happen after the connection is dropped. If this is not necessary, the
server will always disconnect the SCO when this protocol is closed by the client.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>



#### Request {#ScoConnection.RequestDisconnect_Request}

&lt;EMPTY&gt;


### Write {#ScoConnection.Write}

<p>Write <code>data</code> to the SCO connection.
If Write tries to send more data than <code>max_tx_data_size</code>, the protocol will be closed.
Only one Write request may be pending at a time. Additional requests will result in protocol
closure.</p>



#### Request {#ScoConnection.Write_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScoConnectionWriteRequest'>ScoConnectionWriteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#ScoConnection.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScoConnection_Write_Result'>ScoConnection_Write_Result</a></code>
            </td>
        </tr>
</table>

## SearchResults {#SearchResults}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=252)*
<p>Represents an active search which can produce results when peers are connected.  Closing this
protocol will result in the associated search not being performed on new connected peers.</p>


### ServiceFound {#SearchResults.ServiceFound}

<p>Called when a search this client added finds a matching service on a peer.
<code>peer_id</code> is the peer the service was found on.
<code>protocol</code> includes the ProtocolDescriptorList in the service record if it exists
(it is also included in <code>attributes</code>.)
<code>attributes</code> contains all attributes requested from the search that are present on the
peer record.  It may also include additional attributes.
Each ServiceFound call should be acknowledged by replying.
A limited amount of unacknowledged results will be sent on the channel. Results may be
dropped if results are received while too many results are unacknowledged.</p>



#### Request {#SearchResults.ServiceFound_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolDescriptorList'>ProtocolDescriptorList</a></code>
            </td>
        </tr>
        <tr>
            <td><code>attributes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Attribute'>Attribute</a>&gt;:512</code>
            </td>
        </tr>
</table>


#### Response {#SearchResults.ServiceFound_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SearchResults_ServiceFound_Result'>SearchResults_ServiceFound_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### AudioDirectionExt_SetPriority_Response  {#AudioDirectionExt_SetPriority_Response data-text="AudioDirectionExt_SetPriority_Response"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=88)*

&lt;EMPTY&gt;

### AudioOffloadController_Stop_Response  {#AudioOffloadController_Stop_Response data-text="AudioOffloadController_Stop_Response"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=190)*

&lt;EMPTY&gt;

### ConnectionReceiver2_Connected_Response  {#ConnectionReceiver2_Connected_Response data-text="ConnectionReceiver2_Connected_Response"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=239)*

&lt;EMPTY&gt;

### L2capParametersExt_RequestParameters_Response  {#L2capParametersExt_RequestParameters_Response data-text="L2capParametersExt_RequestParameters_Response"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=101)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="L2capParametersExt_RequestParameters_Response.new">
            <td><code>new</code></td>
            <td>
                <code><a class='link' href='#ChannelParameters'>ChannelParameters</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Profile_ClaimSharedPsm_Response  {#Profile_ClaimSharedPsm_Response data-text="Profile_ClaimSharedPsm_Response"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=407)*

&lt;EMPTY&gt;

### Profile_Connect_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Profile_Connect_Response data-text="Profile_Connect_Response"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=352)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Profile_Connect_Response.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#Channel'>Channel</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ScoConnection_Write_Response  {#ScoConnection_Write_Response data-text="ScoConnection_Write_Response"}
*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=126)*

&lt;EMPTY&gt;

### SearchResults_ServiceFound_Response  {#SearchResults_ServiceFound_Response data-text="SearchResults_ServiceFound_Response"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=266)*

&lt;EMPTY&gt;


## **ENUMS**

### A2dpDirectionPriority [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#A2dpDirectionPriority data-text="A2dpDirectionPriority"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=77)*
<p>A2DP packet priority used in <code>AudioDirectionExt</code>. <code>NORMAL</code> should be used whenever audio is not
streaming, and <code>SOURCE</code>/<code>SINK</code> should match the direction audio is being streamed.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="A2dpDirectionPriority.NORMAL">
<td><h3 id="A2dpDirectionPriority.NORMAL" class="add-link hide-from-toc">NORMAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="A2dpDirectionPriority.SOURCE">
<td><h3 id="A2dpDirectionPriority.SOURCE" class="add-link hide-from-toc">SOURCE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="A2dpDirectionPriority.SINK">
<td><h3 id="A2dpDirectionPriority.SINK" class="add-link hide-from-toc">SINK</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### AudioBitsPerSample [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioBitsPerSample data-text="AudioBitsPerSample"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=122)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioBitsPerSample.BPS_16">
<td><h3 id="AudioBitsPerSample.BPS_16" class="add-link hide-from-toc">BPS_16</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioBitsPerSample.BPS_24">
<td><h3 id="AudioBitsPerSample.BPS_24" class="add-link hide-from-toc">BPS_24</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AudioBitsPerSample.BPS_32">
<td><h3 id="AudioBitsPerSample.BPS_32" class="add-link hide-from-toc">BPS_32</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### AudioChannelMode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioChannelMode data-text="AudioChannelMode"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=128)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioChannelMode.MONO">
<td><h3 id="AudioChannelMode.MONO" class="add-link hide-from-toc">MONO</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="AudioChannelMode.STEREO">
<td><h3 id="AudioChannelMode.STEREO" class="add-link hide-from-toc">STEREO</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### AudioSamplingFrequency [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AudioSamplingFrequency data-text="AudioSamplingFrequency"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=115)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AudioSamplingFrequency.HZ_44100">
<td><h3 id="AudioSamplingFrequency.HZ_44100" class="add-link hide-from-toc">HZ_44100</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AudioSamplingFrequency.HZ_48000">
<td><h3 id="AudioSamplingFrequency.HZ_48000" class="add-link hide-from-toc">HZ_48000</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="AudioSamplingFrequency.HZ_88200">
<td><h3 id="AudioSamplingFrequency.HZ_88200" class="add-link hide-from-toc">HZ_88200</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="AudioSamplingFrequency.HZ_96000">
<td><h3 id="AudioSamplingFrequency.HZ_96000" class="add-link hide-from-toc">HZ_96000</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### DataPath [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DataPath data-text="DataPath"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=31)*
<p>Indicates the audio transport that should be used for the data on a synchronous
connection.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DataPath.HOST">
<td><h3 id="DataPath.HOST" class="add-link hide-from-toc">HOST</h3></td>
            <td><code>1</code></td>
            <td><p>The HCI transport. Data will be sent/received through the ScoConnection protocol.</p>
</td>
        </tr>
        <tr id="DataPath.OFFLOAD">
<td><h3 id="DataPath.OFFLOAD" class="add-link hide-from-toc">OFFLOAD</h3></td>
            <td><code>2</code></td>
            <td><p>Transport audio data directly between the controller and the audio hardware.
The ScoConnection protocol will not be used to send/receive data.</p>
</td>
        </tr>
        <tr id="DataPath.TEST">
<td><h3 id="DataPath.TEST" class="add-link hide-from-toc">TEST</h3></td>
            <td><code>3</code></td>
            <td><p>The audio test mode transport. See Core Spec v5.2, Vol 4, Part E, Section 7.6.2 for details.</p>
</td>
        </tr>
</table>

### HfpParameterSet [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HfpParameterSet data-text="HfpParameterSet"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=17)*
<p>Codec parameter sets defined in the Hands-Free Profile specification (v1.8, section 5.7).</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HfpParameterSet.T1">
<td><h3 id="HfpParameterSet.T1" class="add-link hide-from-toc">T1</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="HfpParameterSet.T2">
<td><h3 id="HfpParameterSet.T2" class="add-link hide-from-toc">T2</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="HfpParameterSet.S1">
<td><h3 id="HfpParameterSet.S1" class="add-link hide-from-toc">S1</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="HfpParameterSet.S2">
<td><h3 id="HfpParameterSet.S2" class="add-link hide-from-toc">S2</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="HfpParameterSet.S3">
<td><h3 id="HfpParameterSet.S3" class="add-link hide-from-toc">S3</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="HfpParameterSet.S4">
<td><h3 id="HfpParameterSet.S4" class="add-link hide-from-toc">S4</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="HfpParameterSet.D0">
<td><h3 id="HfpParameterSet.D0" class="add-link hide-from-toc">D0</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="HfpParameterSet.D1">
<td><h3 id="HfpParameterSet.D1" class="add-link hide-from-toc">D1</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
</table>

### ProtocolIdentifier [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ProtocolIdentifier data-text="ProtocolIdentifier"}
Type: <code>uint16</code>

*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=40)*
<p>Defined Protocol Identifiers for the Protocol Descriptor
We intentionally omit deprecated profile identifiers.
From Bluetooth Assigned Numbers:
https://www.bluetooth.com/specifications/assigned-numbers/service-discovery</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ProtocolIdentifier.SDP">
<td><h3 id="ProtocolIdentifier.SDP" class="add-link hide-from-toc">SDP</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.RFCOMM">
<td><h3 id="ProtocolIdentifier.RFCOMM" class="add-link hide-from-toc">RFCOMM</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.ATT">
<td><h3 id="ProtocolIdentifier.ATT" class="add-link hide-from-toc">ATT</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.OBEX">
<td><h3 id="ProtocolIdentifier.OBEX" class="add-link hide-from-toc">OBEX</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.BNEP">
<td><h3 id="ProtocolIdentifier.BNEP" class="add-link hide-from-toc">BNEP</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.HIDP">
<td><h3 id="ProtocolIdentifier.HIDP" class="add-link hide-from-toc">HIDP</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.HARDCOPY_CONTROL_CHANNEL">
<td><h3 id="ProtocolIdentifier.HARDCOPY_CONTROL_CHANNEL" class="add-link hide-from-toc">HARDCOPY_CONTROL_CHANNEL</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.HARDCOPY_DATA_CHANNEL">
<td><h3 id="ProtocolIdentifier.HARDCOPY_DATA_CHANNEL" class="add-link hide-from-toc">HARDCOPY_DATA_CHANNEL</h3></td>
            <td><code>20</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.HARDCOPY_NOTIFICATION">
<td><h3 id="ProtocolIdentifier.HARDCOPY_NOTIFICATION" class="add-link hide-from-toc">HARDCOPY_NOTIFICATION</h3></td>
            <td><code>22</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.AVCTP">
<td><h3 id="ProtocolIdentifier.AVCTP" class="add-link hide-from-toc">AVCTP</h3></td>
            <td><code>23</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.AVDTP">
<td><h3 id="ProtocolIdentifier.AVDTP" class="add-link hide-from-toc">AVDTP</h3></td>
            <td><code>25</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.MCAP_CONTROL_CHANNEL">
<td><h3 id="ProtocolIdentifier.MCAP_CONTROL_CHANNEL" class="add-link hide-from-toc">MCAP_CONTROL_CHANNEL</h3></td>
            <td><code>30</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.MCAP_DATA_CHANNEL">
<td><h3 id="ProtocolIdentifier.MCAP_DATA_CHANNEL" class="add-link hide-from-toc">MCAP_DATA_CHANNEL</h3></td>
            <td><code>31</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolIdentifier.L2CAP">
<td><h3 id="ProtocolIdentifier.L2CAP" class="add-link hide-from-toc">L2CAP</h3></td>
            <td><code>256</code></td>
            <td></td>
        </tr>
</table>

### RxPacketStatus [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RxPacketStatus data-text="RxPacketStatus"}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=95)*
<p>Inbound SCO data has a RxPacketStatus that indicates possible data loss or corruption.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RxPacketStatus.CORRECTLY_RECEIVED_DATA">
<td><h3 id="RxPacketStatus.CORRECTLY_RECEIVED_DATA" class="add-link hide-from-toc">CORRECTLY_RECEIVED_DATA</h3></td>
            <td><code>0</code></td>
            <td><p>The controller marked all data as "good data".</p>
</td>
        </tr>
        <tr id="RxPacketStatus.POSSIBLY_INVALID_DATA">
<td><h3 id="RxPacketStatus.POSSIBLY_INVALID_DATA" class="add-link hide-from-toc">POSSIBLY_INVALID_DATA</h3></td>
            <td><code>1</code></td>
            <td><p>Some of the data may have errors.</p>
</td>
        </tr>
        <tr id="RxPacketStatus.NO_DATA_RECEIVED">
<td><h3 id="RxPacketStatus.NO_DATA_RECEIVED" class="add-link hide-from-toc">NO_DATA_RECEIVED</h3></td>
            <td><code>2</code></td>
            <td><p>All data was lost. The payload will be empty.</p>
</td>
        </tr>
        <tr id="RxPacketStatus.DATA_PARTIALLY_LOST">
<td><h3 id="RxPacketStatus.DATA_PARTIALLY_LOST" class="add-link hide-from-toc">DATA_PARTIALLY_LOST</h3></td>
            <td><code>3</code></td>
            <td><p>Some of the data was lost, and the lost regions of data will be set to 0.</p>
</td>
        </tr>
</table>

### ScoErrorCode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ScoErrorCode data-text="ScoErrorCode"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=9)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ScoErrorCode.FAILURE">
<td><h3 id="ScoErrorCode.FAILURE" class="add-link hide-from-toc">FAILURE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ScoErrorCode.CANCELLED">
<td><h3 id="ScoErrorCode.CANCELLED" class="add-link hide-from-toc">CANCELLED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ScoErrorCode.INVALID_ARGUMENTS">
<td><h3 id="ScoErrorCode.INVALID_ARGUMENTS" class="add-link hide-from-toc">INVALID_ARGUMENTS</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ScoErrorCode.PARAMETERS_REJECTED">
<td><h3 id="ScoErrorCode.PARAMETERS_REJECTED" class="add-link hide-from-toc">PARAMETERS_REJECTED</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### ServiceClassProfileIdentifier [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ServiceClassProfileIdentifier data-text="ServiceClassProfileIdentifier"}
Type: <code>uint16</code>

*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=102)*
<p>Identifiers that are valid for Bluetooth Classes / Profiles.
We intentionally omit classes and profile IDs that are unsupported, deprecated,
or reserved for use by Fuchsia Bluetooth.
These numbers are sourced from the Bluetooth Assigned Numbers for SDP.
https://www.bluetooth.com/specifications/assigned-numbers/service-discovery</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ServiceClassProfileIdentifier.SERIAL_PORT">
<td><h3 id="ServiceClassProfileIdentifier.SERIAL_PORT" class="add-link hide-from-toc">SERIAL_PORT</h3></td>
            <td><code>4353</code></td>
            <td><p>Serial Port Profile (SPP)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.DIALUP_NETWORKING">
<td><h3 id="ServiceClassProfileIdentifier.DIALUP_NETWORKING" class="add-link hide-from-toc">DIALUP_NETWORKING</h3></td>
            <td><code>4355</code></td>
            <td><p>Dial-up Networking Profile (DUN)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.OBEX_OBJECT_PUSH">
<td><h3 id="ServiceClassProfileIdentifier.OBEX_OBJECT_PUSH" class="add-link hide-from-toc">OBEX_OBJECT_PUSH</h3></td>
            <td><code>4357</code></td>
            <td><p>Object Push Profile (OPP)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.OPEX_FILE_TRANSFER">
<td><h3 id="ServiceClassProfileIdentifier.OPEX_FILE_TRANSFER" class="add-link hide-from-toc">OPEX_FILE_TRANSFER</h3></td>
            <td><code>4358</code></td>
            <td><p>File Transfer Profile (FTP)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.HEADSET">
<td><h3 id="ServiceClassProfileIdentifier.HEADSET" class="add-link hide-from-toc">HEADSET</h3></td>
            <td><code>4360</code></td>
            <td><p>Headset Profile (HSP)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.HEADSET_AUDIO_GATEWAY">
<td><h3 id="ServiceClassProfileIdentifier.HEADSET_AUDIO_GATEWAY" class="add-link hide-from-toc">HEADSET_AUDIO_GATEWAY</h3></td>
            <td><code>4370</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.HEADSET_HS">
<td><h3 id="ServiceClassProfileIdentifier.HEADSET_HS" class="add-link hide-from-toc">HEADSET_HS</h3></td>
            <td><code>4401</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.AUDIO_SOURCE">
<td><h3 id="ServiceClassProfileIdentifier.AUDIO_SOURCE" class="add-link hide-from-toc">AUDIO_SOURCE</h3></td>
            <td><code>4362</code></td>
            <td><p>Advanced Audio Distribution Profile (A2DP)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.AUDIO_SINK">
<td><h3 id="ServiceClassProfileIdentifier.AUDIO_SINK" class="add-link hide-from-toc">AUDIO_SINK</h3></td>
            <td><code>4363</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.ADVANCED_AUDIO_DISTRIBUTION">
<td><h3 id="ServiceClassProfileIdentifier.ADVANCED_AUDIO_DISTRIBUTION" class="add-link hide-from-toc">ADVANCED_AUDIO_DISTRIBUTION</h3></td>
            <td><code>4365</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.AV_REMOTE_CONTROL_TARGET">
<td><h3 id="ServiceClassProfileIdentifier.AV_REMOTE_CONTROL_TARGET" class="add-link hide-from-toc">AV_REMOTE_CONTROL_TARGET</h3></td>
            <td><code>4364</code></td>
            <td><p>Audio/Video Remote Control Profile (AVRCP)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.AV_REMOTE_CONTROL">
<td><h3 id="ServiceClassProfileIdentifier.AV_REMOTE_CONTROL" class="add-link hide-from-toc">AV_REMOTE_CONTROL</h3></td>
            <td><code>4366</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.AV_REMOTE_CONTROL_CONTROLLER">
<td><h3 id="ServiceClassProfileIdentifier.AV_REMOTE_CONTROL_CONTROLLER" class="add-link hide-from-toc">AV_REMOTE_CONTROL_CONTROLLER</h3></td>
            <td><code>4367</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.PANU">
<td><h3 id="ServiceClassProfileIdentifier.PANU" class="add-link hide-from-toc">PANU</h3></td>
            <td><code>4373</code></td>
            <td><p>Personal Area Networking (PAN)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.NAP">
<td><h3 id="ServiceClassProfileIdentifier.NAP" class="add-link hide-from-toc">NAP</h3></td>
            <td><code>4374</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.GN">
<td><h3 id="ServiceClassProfileIdentifier.GN" class="add-link hide-from-toc">GN</h3></td>
            <td><code>4375</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.HANDSFREE">
<td><h3 id="ServiceClassProfileIdentifier.HANDSFREE" class="add-link hide-from-toc">HANDSFREE</h3></td>
            <td><code>4382</code></td>
            <td><p>Hands-Free Profile (HFP)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.HANDSFREE_AUDIO_GATEWAY">
<td><h3 id="ServiceClassProfileIdentifier.HANDSFREE_AUDIO_GATEWAY" class="add-link hide-from-toc">HANDSFREE_AUDIO_GATEWAY</h3></td>
            <td><code>4383</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.HUMAN_INTERFACE_DEVICE">
<td><h3 id="ServiceClassProfileIdentifier.HUMAN_INTERFACE_DEVICE" class="add-link hide-from-toc">HUMAN_INTERFACE_DEVICE</h3></td>
            <td><code>4388</code></td>
            <td><p>Human Interface Device Profile (HID)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.SIM_ACCESS">
<td><h3 id="ServiceClassProfileIdentifier.SIM_ACCESS" class="add-link hide-from-toc">SIM_ACCESS</h3></td>
            <td><code>4397</code></td>
            <td><p>Sim Access Profile (SAP)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.PHONEBOOK_PCE">
<td><h3 id="ServiceClassProfileIdentifier.PHONEBOOK_PCE" class="add-link hide-from-toc">PHONEBOOK_PCE</h3></td>
            <td><code>4398</code></td>
            <td><p>Phonebook Access Profile (PBAP)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.PHONEBOOK_PSE">
<td><h3 id="ServiceClassProfileIdentifier.PHONEBOOK_PSE" class="add-link hide-from-toc">PHONEBOOK_PSE</h3></td>
            <td><code>4399</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.PHONEBOOK">
<td><h3 id="ServiceClassProfileIdentifier.PHONEBOOK" class="add-link hide-from-toc">PHONEBOOK</h3></td>
            <td><code>4400</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.MESSAGE_ACCESS_SERVER">
<td><h3 id="ServiceClassProfileIdentifier.MESSAGE_ACCESS_SERVER" class="add-link hide-from-toc">MESSAGE_ACCESS_SERVER</h3></td>
            <td><code>4402</code></td>
            <td><p>Message Access Profile (MAP)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.MESSAGE_NOTIFICATION_SERVER">
<td><h3 id="ServiceClassProfileIdentifier.MESSAGE_NOTIFICATION_SERVER" class="add-link hide-from-toc">MESSAGE_NOTIFICATION_SERVER</h3></td>
            <td><code>4403</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.MESSAGE_ACCESS_PROFILE">
<td><h3 id="ServiceClassProfileIdentifier.MESSAGE_ACCESS_PROFILE" class="add-link hide-from-toc">MESSAGE_ACCESS_PROFILE</h3></td>
            <td><code>4404</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.MPS_PROFILE">
<td><h3 id="ServiceClassProfileIdentifier.MPS_PROFILE" class="add-link hide-from-toc">MPS_PROFILE</h3></td>
            <td><code>4410</code></td>
            <td><p>Multi-Profile Specification (MPS)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.MPS_CLASS">
<td><h3 id="ServiceClassProfileIdentifier.MPS_CLASS" class="add-link hide-from-toc">MPS_CLASS</h3></td>
            <td><code>4411</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.PNP_INFORMATION">
<td><h3 id="ServiceClassProfileIdentifier.PNP_INFORMATION" class="add-link hide-from-toc">PNP_INFORMATION</h3></td>
            <td><code>4608</code></td>
            <td><p>Device Identification Profile (DI)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.GENERIC_NETWORKING">
<td><h3 id="ServiceClassProfileIdentifier.GENERIC_NETWORKING" class="add-link hide-from-toc">GENERIC_NETWORKING</h3></td>
            <td><code>4609</code></td>
            <td><p>Generic Networking</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.GENERIC_FILE_TRANSFER">
<td><h3 id="ServiceClassProfileIdentifier.GENERIC_FILE_TRANSFER" class="add-link hide-from-toc">GENERIC_FILE_TRANSFER</h3></td>
            <td><code>4610</code></td>
            <td><p>Generic File Transfer</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.GENERIC_AUDIO">
<td><h3 id="ServiceClassProfileIdentifier.GENERIC_AUDIO" class="add-link hide-from-toc">GENERIC_AUDIO</h3></td>
            <td><code>4611</code></td>
            <td><p>Generic Audio</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.GENERIC_TELEPHONY">
<td><h3 id="ServiceClassProfileIdentifier.GENERIC_TELEPHONY" class="add-link hide-from-toc">GENERIC_TELEPHONY</h3></td>
            <td><code>4612</code></td>
            <td><p>Generic Telephony</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.VIDEO_SOURCE">
<td><h3 id="ServiceClassProfileIdentifier.VIDEO_SOURCE" class="add-link hide-from-toc">VIDEO_SOURCE</h3></td>
            <td><code>4867</code></td>
            <td><p>Video Distribution Profile (VDP)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.VIDEO_SINK">
<td><h3 id="ServiceClassProfileIdentifier.VIDEO_SINK" class="add-link hide-from-toc">VIDEO_SINK</h3></td>
            <td><code>4868</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.VIDEO_DISTRIBUTION">
<td><h3 id="ServiceClassProfileIdentifier.VIDEO_DISTRIBUTION" class="add-link hide-from-toc">VIDEO_DISTRIBUTION</h3></td>
            <td><code>4869</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.HDP">
<td><h3 id="ServiceClassProfileIdentifier.HDP" class="add-link hide-from-toc">HDP</h3></td>
            <td><code>5120</code></td>
            <td><p>Health Device Profile (HDP)</p>
</td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.HDP_SOURCE">
<td><h3 id="ServiceClassProfileIdentifier.HDP_SOURCE" class="add-link hide-from-toc">HDP_SOURCE</h3></td>
            <td><code>5121</code></td>
            <td></td>
        </tr>
        <tr id="ServiceClassProfileIdentifier.HDP_SINK">
<td><h3 id="ServiceClassProfileIdentifier.HDP_SINK" class="add-link hide-from-toc">HDP_SINK</h3></td>
            <td><code>5122</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### Attribute  {#Attribute data-text="Attribute"}


*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=213)*
<p>A generic attribute, used for protocol information;</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Attribute.id">
<td><h3 id="Attribute.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="Attribute.element">
<td><h3 id="Attribute.element" class="add-link hide-from-toc">2</h3></td>
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#DataElement'>DataElement</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
</table>

### AudioAacSupport  {#AudioAacSupport data-text="AudioAacSupport"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=107)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### AudioOffloadConfiguration  {#AudioOffloadConfiguration data-text="AudioOffloadConfiguration"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=138)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioOffloadConfiguration.codec">
<td><h3 id="AudioOffloadConfiguration.codec" class="add-link hide-from-toc">1</h3></td>
            <td><code>codec</code></td>
            <td>
                <code><a class='link' href='#AudioOffloadFeatures'>AudioOffloadFeatures</a></code>
            </td>
            <td><p>The audio codec to use for offloading.
Required.</p>
</td>
        </tr>
        <tr id="AudioOffloadConfiguration.max_latency">
<td><h3 id="AudioOffloadConfiguration.max_latency" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_latency</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Maximum latency allowed in milliseconds before queued packets are
flushed.
Optional. If omitted, automatic flushing is disabled.</p>
</td>
        </tr>
        <tr id="AudioOffloadConfiguration.scms_t_enable">
<td><h3 id="AudioOffloadConfiguration.scms_t_enable" class="add-link hide-from-toc">3</h3></td>
            <td><code>scms_t_enable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether SCMS-T content protection is enabled.
Optional. If omitted, SCMS-T content protection is disabled.</p>
</td>
        </tr>
        <tr id="AudioOffloadConfiguration.sampling_frequency">
<td><h3 id="AudioOffloadConfiguration.sampling_frequency" class="add-link hide-from-toc">4</h3></td>
            <td><code>sampling_frequency</code></td>
            <td>
                <code><a class='link' href='#AudioSamplingFrequency'>AudioSamplingFrequency</a></code>
            </td>
            <td><p>The sampling frequency of the audio stream.
Required.</p>
</td>
        </tr>
        <tr id="AudioOffloadConfiguration.bits_per_sample">
<td><h3 id="AudioOffloadConfiguration.bits_per_sample" class="add-link hide-from-toc">5</h3></td>
            <td><code>bits_per_sample</code></td>
            <td>
                <code><a class='link' href='#AudioBitsPerSample'>AudioBitsPerSample</a></code>
            </td>
            <td><p>The number of bits per sample of the audio stream.
Required.</p>
</td>
        </tr>
        <tr id="AudioOffloadConfiguration.channel_mode">
<td><h3 id="AudioOffloadConfiguration.channel_mode" class="add-link hide-from-toc">6</h3></td>
            <td><code>channel_mode</code></td>
            <td>
                <code><a class='link' href='#AudioChannelMode'>AudioChannelMode</a></code>
            </td>
            <td><p>The channel mode of the audio stream.
Required.</p>
</td>
        </tr>
        <tr id="AudioOffloadConfiguration.encoded_bit_rate">
<td><h3 id="AudioOffloadConfiguration.encoded_bit_rate" class="add-link hide-from-toc">7</h3></td>
            <td><code>encoded_bit_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The encoded audio bitrate in bits per second. Must be at most
16,777,215.
Optional. If omitted, the bitrate is unspecified/unused.</p>
</td>
        </tr>
        <tr id="AudioOffloadConfiguration.encoder_settings">
<td><h3 id="AudioOffloadConfiguration.encoder_settings" class="add-link hide-from-toc">8</h3></td>
            <td><code>encoder_settings</code></td>
            <td>
                <code><a class='link' href='#AudioEncoderSettings'>AudioEncoderSettings</a></code>
            </td>
            <td><p>Codec-specific encoder settings.
Required.</p>
</td>
        </tr>
</table>

### AudioOffloadExt_GetSupportedFeatures_Response  {#AudioOffloadExt_GetSupportedFeatures_Response data-text="AudioOffloadExt_GetSupportedFeatures_Response"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=196)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioOffloadExt_GetSupportedFeatures_Response.audio_offload_features">
<td><h3 id="AudioOffloadExt_GetSupportedFeatures_Response.audio_offload_features" class="add-link hide-from-toc">1</h3></td>
            <td><code>audio_offload_features</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AudioOffloadFeatures'>AudioOffloadFeatures</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### AudioSbcSupport  {#AudioSbcSupport data-text="AudioSbcSupport"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=106)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### Channel [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Channel data-text="Channel"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=44)*
<p>A channel opened to a peer.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Channel.socket">
<td><h3 id="Channel.socket" class="add-link hide-from-toc">1</h3></td>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Deprecated.
Socket interface for sending/receiving SDUs on the channel.
The channel will be closed if both this socket and the Connection are closed.
Always present.</p>
<p><b>DEPRECATED </b>- Use connection instead</p></td>
        </tr>
        <tr id="Channel.channel_mode">
<td><h3 id="Channel.channel_mode" class="add-link hide-from-toc">2</h3></td>
            <td><code>channel_mode</code></td>
            <td>
                <code><a class='link' href='#ChannelMode'>ChannelMode</a></code>
            </td>
            <td><p>Channel mode accepted by the peer.
Always present.</p>
</td>
        </tr>
        <tr id="Channel.max_tx_sdu_size">
<td><h3 id="Channel.max_tx_sdu_size" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_tx_sdu_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Maximum SDU size the peer is capable of accepting.
Always present.</p>
</td>
        </tr>
        <tr id="Channel.ext_direction">
<td><h3 id="Channel.ext_direction" class="add-link hide-from-toc">4</h3></td>
            <td><code>ext_direction</code></td>
            <td>
                <code>client_end:<a class='link' href='#AudioDirectionExt'>AudioDirectionExt</a></code>
            </td>
            <td><p>Audio Direction priority extension. See <code>AudioDirectionExt</code>.
Present only if supported.</p>
</td>
        </tr>
        <tr id="Channel.flush_timeout">
<td><h3 id="Channel.flush_timeout" class="add-link hide-from-toc">5</h3></td>
            <td><code>flush_timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Channel.ext_l2cap">
<td><h3 id="Channel.ext_l2cap" class="add-link hide-from-toc">6</h3></td>
            <td><code>ext_l2cap</code></td>
            <td>
                <code>client_end:<a class='link' href='#L2capParametersExt'>L2capParametersExt</a></code>
            </td>
            <td><p>L2CAP parameter extension. See <code>L2capParametersExt</code>.
Always present for L2CAP Channels, never present for other Channels.</p>
</td>
        </tr>
        <tr id="Channel.ext_audio_offload">
<td><h3 id="Channel.ext_audio_offload" class="add-link hide-from-toc">7</h3></td>
            <td><code>ext_audio_offload</code></td>
            <td>
                <code>client_end:<a class='link' href='#AudioOffloadExt'>AudioOffloadExt</a></code>
            </td>
            <td><p>Audio offload extension. See <code>AudioOffloadExt</code>.
Present only if supported.</p>
</td>
        </tr>
        <tr id="Channel.connection">
<td><h3 id="Channel.connection" class="add-link hide-from-toc">8</h3></td>
            <td><code>connection</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Channel'>Channel</a></code>
            </td>
            <td><p>Protocol for sending/receiving SDUs on the channel.
If present, closing this and <code>socket</code> will close the channel.</p>
</td>
        </tr>
</table>

### ConnectionReceiver2ConnectedRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectionReceiver2ConnectedRequest data-text="ConnectionReceiver2ConnectedRequest"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=235)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectionReceiver2ConnectedRequest.peer_id">
<td><h3 id="ConnectionReceiver2ConnectedRequest.peer_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionReceiver2ConnectedRequest.channel">
<td><h3 id="ConnectionReceiver2ConnectedRequest.channel" class="add-link hide-from-toc">2</h3></td>
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#Channel'>Channel</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionReceiver2ConnectedRequest.protocol">
<td><h3 id="ConnectionReceiver2ConnectedRequest.protocol" class="add-link hide-from-toc">3</h3></td>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolDescriptorList'>ProtocolDescriptorList</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Information  {#Information data-text="Information"}


*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=196)*
<p>Human-readable information about a service. Strings are encoded in UTF-8.
See Bluetooth Specification v5.2 Vol 3, Part B, Sections 5.1.15 through 5.1.17</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Information.language">
<td><h3 id="Information.language" class="add-link hide-from-toc">1</h3></td>
            <td><code>language</code></td>
            <td>
                <code>string:2</code>
            </td>
            <td><p>Language that the other fields in this table are in.
Must be two characters long and a valid ICO 639:1988 identifier.
Must be present.</p>
</td>
        </tr>
        <tr id="Information.name">
<td><h3 id="Information.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>Service name</p>
</td>
        </tr>
        <tr id="Information.description">
<td><h3 id="Information.description" class="add-link hide-from-toc">3</h3></td>
            <td><code>description</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>A human-readable description</p>
</td>
        </tr>
        <tr id="Information.provider">
<td><h3 id="Information.provider" class="add-link hide-from-toc">4</h3></td>
            <td><code>provider</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>The provider of this service (person or organization)</p>
</td>
        </tr>
</table>

### L2capParameters  {#L2capParameters data-text="L2capParameters"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=25)*
<p>The parameters associated with a connection over the L2CAP protocol.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="L2capParameters.psm">
<td><h3 id="L2capParameters.psm" class="add-link hide-from-toc">1</h3></td>
            <td><code>psm</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Required. L2CAP PSM for the connection. See the defined PSMs in <code>service.fidl</code>.</p>
</td>
        </tr>
        <tr id="L2capParameters.parameters">
<td><h3 id="L2capParameters.parameters" class="add-link hide-from-toc">2</h3></td>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#ChannelParameters'>ChannelParameters</a></code>
            </td>
            <td><p>Optional. L2CAP channel parameters.</p>
</td>
        </tr>
</table>

### ProfileAdvertiseRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProfileAdvertiseRequest data-text="ProfileAdvertiseRequest"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=302)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProfileAdvertiseRequest.services">
<td><h3 id="ProfileAdvertiseRequest.services" class="add-link hide-from-toc">1</h3></td>
            <td><code>services</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ServiceDefinition'>ServiceDefinition</a>&gt;:32</code>
            </td>
            <td><p>The set of definitions describing the services that will be registered.
Required.</p>
</td>
        </tr>
        <tr id="ProfileAdvertiseRequest.receiver">
<td><h3 id="ProfileAdvertiseRequest.receiver" class="add-link hide-from-toc">2</h3></td>
            <td><code>receiver</code></td>
            <td>
                <code>client_end:<a class='link' href='#ConnectionReceiver'>ConnectionReceiver</a></code>
            </td>
            <td><p>Receives connections made to the advertised services.
Either <code>receiver</code> or <code>connection_receiver</code> is required.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 27</span></div>
</td>
        </tr>
        <tr id="ProfileAdvertiseRequest.parameters">
<td><h3 id="ProfileAdvertiseRequest.parameters" class="add-link hide-from-toc">3</h3></td>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#ChannelParameters'>ChannelParameters</a></code>
            </td>
            <td><p>The default parameters used to configure L2CAP connections on the <code>receiver</code>.
Optional. See <code>ChannelParameters</code> for defaults.</p>
</td>
        </tr>
        <tr id="ProfileAdvertiseRequest.connection_receiver">
<td><h3 id="ProfileAdvertiseRequest.connection_receiver" class="add-link hide-from-toc">4</h3></td>
            <td><code>connection_receiver</code></td>
            <td>
                <code>client_end:<a class='link' href='#ConnectionReceiver2'>ConnectionReceiver2</a></code>
            </td>
            <td><p>Receives connections made to the advertised services.
Either <code>receiver</code> or <code>connection_receiver</code> is required.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
</table>

### ProfileClaimSharedPsmRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProfileClaimSharedPsmRequest data-text="ProfileClaimSharedPsmRequest"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=399)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProfileClaimSharedPsmRequest.psm">
<td><h3 id="ProfileClaimSharedPsmRequest.psm" class="add-link hide-from-toc">1</h3></td>
            <td><code>psm</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Required. Fixed L2CAP PSM to claim (see defined PSMs in <code>service.fidl</code>).</p>
</td>
        </tr>
        <tr id="ProfileClaimSharedPsmRequest.receiver">
<td><h3 id="ProfileClaimSharedPsmRequest.receiver" class="add-link hide-from-toc">2</h3></td>
            <td><code>receiver</code></td>
            <td>
                <code>client_end:<a class='link' href='#ConnectionReceiver2'>ConnectionReceiver2</a></code>
            </td>
            <td><p>Required. Receives inbound L2CAP connections on <code>psm</code>.</p>
</td>
        </tr>
        <tr id="ProfileClaimSharedPsmRequest.parameters">
<td><h3 id="ProfileClaimSharedPsmRequest.parameters" class="add-link hide-from-toc">3</h3></td>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#ChannelParameters'>ChannelParameters</a></code>
            </td>
            <td><p>Optional. Default parameters used to configure inbound L2CAP connections on <code>psm</code>.
See <code>ChannelParameters</code> for defaults.</p>
</td>
        </tr>
</table>

### ProfileConnectScoRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProfileConnectScoRequest data-text="ProfileConnectScoRequest"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=371)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProfileConnectScoRequest.peer_id">
<td><h3 id="ProfileConnectScoRequest.peer_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="ProfileConnectScoRequest.initiator">
<td><h3 id="ProfileConnectScoRequest.initiator" class="add-link hide-from-toc">2</h3></td>
            <td><code>initiator</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="ProfileConnectScoRequest.params">
<td><h3 id="ProfileConnectScoRequest.params" class="add-link hide-from-toc">3</h3></td>
            <td><code>params</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ScoConnectionParameters'>ScoConnectionParameters</a>&gt;</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="ProfileConnectScoRequest.connection">
<td><h3 id="ProfileConnectScoRequest.connection" class="add-link hide-from-toc">4</h3></td>
            <td><code>connection</code></td>
            <td>
                <code>server_end:<a class='link' href='#ScoConnection'>ScoConnection</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
</table>

### ProfileDescriptor  {#ProfileDescriptor data-text="ProfileDescriptor"}


*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=179)*
<p>A description of a profile that this service conforms to.
See Bluetooth Specification v5.2 Vol 3, Part B, Section 5.1.11</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProfileDescriptor.profile_id">
<td><h3 id="ProfileDescriptor.profile_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>profile_id</code></td>
            <td>
                <code><a class='link' href='#ServiceClassProfileIdentifier'>ServiceClassProfileIdentifier</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="ProfileDescriptor.major_version">
<td><h3 id="ProfileDescriptor.major_version" class="add-link hide-from-toc">2</h3></td>
            <td><code>major_version</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="ProfileDescriptor.minor_version">
<td><h3 id="ProfileDescriptor.minor_version" class="add-link hide-from-toc">3</h3></td>
            <td><code>minor_version</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
</table>

### ProfileSearchRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProfileSearchRequest data-text="ProfileSearchRequest"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=332)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProfileSearchRequest.service_uuid">
<td><h3 id="ProfileSearchRequest.service_uuid" class="add-link hide-from-toc">1</h3></td>
            <td><code>service_uuid</code></td>
            <td>
                <code><a class='link' href='#ServiceClassProfileIdentifier'>ServiceClassProfileIdentifier</a></code>
            </td>
            <td><p>Required - only one of <code>service_uuid</code> or <code>full_uuid</code> should be present.</p>
</td>
        </tr>
        <tr id="ProfileSearchRequest.attr_ids">
<td><h3 id="ProfileSearchRequest.attr_ids" class="add-link hide-from-toc">2</h3></td>
            <td><code>attr_ids</code></td>
            <td>
                <code>vector&lt;uint16&gt;:512</code>
            </td>
            <td><p>Optional.</p>
</td>
        </tr>
        <tr id="ProfileSearchRequest.results">
<td><h3 id="ProfileSearchRequest.results" class="add-link hide-from-toc">3</h3></td>
            <td><code>results</code></td>
            <td>
                <code>client_end:<a class='link' href='#SearchResults'>SearchResults</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="ProfileSearchRequest.full_uuid">
<td><h3 id="ProfileSearchRequest.full_uuid" class="add-link hide-from-toc">4</h3></td>
            <td><code>full_uuid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a></code>
            </td>
            <td><p>Required - only one of <code>full_uuid</code> or <code>service_uuid</code> should be present.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
</table>

### Profile_Advertise_Response  {#Profile_Advertise_Response data-text="Profile_Advertise_Response"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=317)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Profile_Advertise_Response.services">
<td><h3 id="Profile_Advertise_Response.services" class="add-link hide-from-toc">1</h3></td>
            <td><code>services</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ServiceDefinition'>ServiceDefinition</a>&gt;:32</code>
            </td>
            <td><p>Set of service definitions as registered by the SDP server, updated with definitions
for requested dyanmic PSM &amp; RFCOMM assignments.</p>
</td>
        </tr>
</table>

### ProtocolDescriptor  {#ProtocolDescriptor data-text="ProtocolDescriptor"}


*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=86)*
<p>Identifies a communications protocol along with protocol-specific parameters.
Usually used to describe a protocol endpoint in a ProtocolDescriptorList.
Use <code>PSM_DYNAMIC</code> in the L2CAP protocol-specific <code>params</code> to specify a PSM that is dynamically
assigned.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProtocolDescriptor.protocol">
<td><h3 id="ProtocolDescriptor.protocol" class="add-link hide-from-toc">1</h3></td>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolIdentifier'>ProtocolIdentifier</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="ProtocolDescriptor.params">
<td><h3 id="ProtocolDescriptor.params" class="add-link hide-from-toc">2</h3></td>
            <td><code>params</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DataElement'>DataElement</a>&gt;:255</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
</table>

### RfcommParameters  {#RfcommParameters data-text="RfcommParameters"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=19)*
<p>The parameters associated with a connection over the RFCOMM protocol.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RfcommParameters.channel">
<td><h3 id="RfcommParameters.channel" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#RfcommChannel'>RfcommChannel</a></code>
            </td>
            <td><p>Required. RFCOMM channel for the connection.</p>
</td>
        </tr>
</table>

### ScoConnectionParameters  {#ScoConnectionParameters data-text="ScoConnectionParameters"}


*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=44)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScoConnectionParameters.parameter_set">
<td><h3 id="ScoConnectionParameters.parameter_set" class="add-link hide-from-toc">1</h3></td>
            <td><code>parameter_set</code></td>
            <td>
                <code><a class='link' href='#HfpParameterSet'>HfpParameterSet</a></code>
            </td>
            <td><p>Set of SCO parameters from the Hands-Free Profile specification.
Required.</p>
</td>
        </tr>
        <tr id="ScoConnectionParameters.air_coding_format">
<td><h3 id="ScoConnectionParameters.air_coding_format" class="add-link hide-from-toc">2</h3></td>
            <td><code>air_coding_format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#AssignedCodingFormat'>AssignedCodingFormat</a></code>
            </td>
            <td><p>The over-the-air coding format used for transmitted and received data.
Required.</p>
</td>
        </tr>
        <tr id="ScoConnectionParameters.air_frame_size">
<td><h3 id="ScoConnectionParameters.air_frame_size" class="add-link hide-from-toc">3</h3></td>
            <td><code>air_frame_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Frame size produced by the codec in the context of over-the-air coding.
Required.</p>
</td>
        </tr>
        <tr id="ScoConnectionParameters.io_bandwidth">
<td><h3 id="ScoConnectionParameters.io_bandwidth" class="add-link hide-from-toc">4</h3></td>
            <td><code>io_bandwidth</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Host-controller data rate in bytes/second.
Required.</p>
</td>
        </tr>
        <tr id="ScoConnectionParameters.io_coding_format">
<td><h3 id="ScoConnectionParameters.io_coding_format" class="add-link hide-from-toc">5</h3></td>
            <td><code>io_coding_format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#AssignedCodingFormat'>AssignedCodingFormat</a></code>
            </td>
            <td><p>The coding format used over the transport.
Required.</p>
</td>
        </tr>
        <tr id="ScoConnectionParameters.io_frame_size">
<td><h3 id="ScoConnectionParameters.io_frame_size" class="add-link hide-from-toc">6</h3></td>
            <td><code>io_frame_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The number of bits in each sample/frame of data.
Required.</p>
</td>
        </tr>
        <tr id="ScoConnectionParameters.io_pcm_data_format">
<td><h3 id="ScoConnectionParameters.io_pcm_data_format" class="add-link hide-from-toc">7</h3></td>
            <td><code>io_pcm_data_format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.audio/'>fuchsia.hardware.audio</a>/<a class='link' href='../fuchsia.hardware.audio/#SampleFormat'>SampleFormat</a></code>
            </td>
            <td><p>The data format over the transport for linear samples.
Ignored for non-linear coding formats.
Optional.
SIGNED indicates 2's complement sign encoding.
FLOAT is not supported.</p>
</td>
        </tr>
        <tr id="ScoConnectionParameters.io_pcm_sample_payload_msb_position">
<td><h3 id="ScoConnectionParameters.io_pcm_sample_payload_msb_position" class="add-link hide-from-toc">8</h3></td>
            <td><code>io_pcm_sample_payload_msb_position</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>For linear samples, indicates how many bit positions the MSB of the sample is away
from the MSB of the data.
Ignored for non-linear coding formats.
Optional.
Default: 0.</p>
</td>
        </tr>
        <tr id="ScoConnectionParameters.path">
<td><h3 id="ScoConnectionParameters.path" class="add-link hide-from-toc">9</h3></td>
            <td><code>path</code></td>
            <td>
                <code><a class='link' href='#DataPath'>DataPath</a></code>
            </td>
            <td><p>The data transport.
Required.</p>
</td>
        </tr>
        <tr id="ScoConnectionParameters.max_tx_data_size">
<td><h3 id="ScoConnectionParameters.max_tx_data_size" class="add-link hide-from-toc">10</h3></td>
            <td><code>max_tx_data_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Indicates the maximum data buffer size that may be sent.
Optional. Only present after a connection has successfully been connected. Ignored when
requesting a connection.</p>
</td>
        </tr>
</table>

### ScoConnectionWriteRequest  {#ScoConnectionWriteRequest data-text="ScoConnectionWriteRequest"}


*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=124)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScoConnectionWriteRequest.data">
<td><h3 id="ScoConnectionWriteRequest.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### ScoConnection_Read_Response  {#ScoConnection_Read_Response data-text="ScoConnection_Read_Response"}


*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=115)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScoConnection_Read_Response.status_flag">
<td><h3 id="ScoConnection_Read_Response.status_flag" class="add-link hide-from-toc">1</h3></td>
            <td><code>status_flag</code></td>
            <td>
                <code><a class='link' href='#RxPacketStatus'>RxPacketStatus</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ScoConnection_Read_Response.data">
<td><h3 id="ScoConnection_Read_Response.data" class="add-link hide-from-toc">2</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### ServiceDefinition  {#ServiceDefinition data-text="ServiceDefinition"}


*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=240)*
<p>Definition for a service that is to be advertised as available via Bluetooth BR/EDR.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ServiceDefinition.service_class_uuids">
<td><h3 id="ServiceDefinition.service_class_uuids" class="add-link hide-from-toc">1</h3></td>
            <td><code>service_class_uuids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a>&gt;:255</code>
            </td>
            <td><p>UUIDs of service classes that this service record conforms to.
This field is required - all advertised services must have at least one service class.</p>
</td>
        </tr>
        <tr id="ServiceDefinition.protocol_descriptor_list">
<td><h3 id="ServiceDefinition.protocol_descriptor_list" class="add-link hide-from-toc">2</h3></td>
            <td><code>protocol_descriptor_list</code></td>
            <td>
                <code><a class='link' href='#ProtocolDescriptorList'>ProtocolDescriptorList</a></code>
            </td>
            <td><p>Specification for the primary protocol that can be used to gain access to this
service, with their protocol-specific identifiers.
This is ordered from lowest level (typically L2CAP) to highest.</p>
</td>
        </tr>
        <tr id="ServiceDefinition.additional_protocol_descriptor_lists">
<td><h3 id="ServiceDefinition.additional_protocol_descriptor_lists" class="add-link hide-from-toc">3</h3></td>
            <td><code>additional_protocol_descriptor_lists</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProtocolDescriptorList'>ProtocolDescriptorList</a>&gt;:255</code>
            </td>
            <td><p>Additional protocol descriptor lists, if the service requires more channels
in addition to the main service.</p>
</td>
        </tr>
        <tr id="ServiceDefinition.profile_descriptors">
<td><h3 id="ServiceDefinition.profile_descriptors" class="add-link hide-from-toc">4</h3></td>
            <td><code>profile_descriptors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProfileDescriptor'>ProfileDescriptor</a>&gt;:255</code>
            </td>
            <td><p>Bluetooth profiles that are supported by this service.</p>
</td>
        </tr>
        <tr id="ServiceDefinition.information">
<td><h3 id="ServiceDefinition.information" class="add-link hide-from-toc">5</h3></td>
            <td><code>information</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Information'>Information</a>&gt;:85</code>
            </td>
            <td><p>Human-readable service information, in one or more languages.
The first set of information is considered the primary language.</p>
</td>
        </tr>
        <tr id="ServiceDefinition.additional_attributes">
<td><h3 id="ServiceDefinition.additional_attributes" class="add-link hide-from-toc">6</h3></td>
            <td><code>additional_attributes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Attribute'>Attribute</a>&gt;:65023</code>
            </td>
            <td><p>Additional attributes to be included in the Service Definition for specific
services or profiles.
All of these attributes should have an Attribute ID above 0x0200.</p>
</td>
        </tr>
</table>


## **UNIONS**

### AudioDirectionExt_SetPriority_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#AudioDirectionExt_SetPriority_Result data-text="AudioDirectionExt_SetPriority_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=88)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioDirectionExt_SetPriority_Result.response">
<td><h3 id="AudioDirectionExt_SetPriority_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AudioDirectionExt_SetPriority_Response'>AudioDirectionExt_SetPriority_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="AudioDirectionExt_SetPriority_Result.err">
<td><h3 id="AudioDirectionExt_SetPriority_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#ErrorCode'>ErrorCode</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="AudioDirectionExt_SetPriority_Result.framework_err">
<td><h3 id="AudioDirectionExt_SetPriority_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### AudioEncoderSettings [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#AudioEncoderSettings data-text="AudioEncoderSettings"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=133)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioEncoderSettings.sbc">
<td><h3 id="AudioEncoderSettings.sbc" class="add-link hide-from-toc">1</h3></td>
            <td><code>sbc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#SbcEncoderSettings'>SbcEncoderSettings</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="AudioEncoderSettings.aac">
<td><h3 id="AudioEncoderSettings.aac" class="add-link hide-from-toc">2</h3></td>
            <td><code>aac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AacEncoderSettings'>AacEncoderSettings</a></code>
            </td>
            <td></td>
        </tr>
</table>

### AudioOffloadController_Stop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#AudioOffloadController_Stop_Result data-text="AudioOffloadController_Stop_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=190)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioOffloadController_Stop_Result.response">
<td><h3 id="AudioOffloadController_Stop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AudioOffloadController_Stop_Response'>AudioOffloadController_Stop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="AudioOffloadController_Stop_Result.framework_err">
<td><h3 id="AudioOffloadController_Stop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### AudioOffloadExt_GetSupportedFeatures_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#AudioOffloadExt_GetSupportedFeatures_Result data-text="AudioOffloadExt_GetSupportedFeatures_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=196)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioOffloadExt_GetSupportedFeatures_Result.response">
<td><h3 id="AudioOffloadExt_GetSupportedFeatures_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AudioOffloadExt_GetSupportedFeatures_Response'>AudioOffloadExt_GetSupportedFeatures_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="AudioOffloadExt_GetSupportedFeatures_Result.framework_err">
<td><h3 id="AudioOffloadExt_GetSupportedFeatures_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### AudioOffloadFeatures [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#AudioOffloadFeatures data-text="AudioOffloadFeatures"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=110)*
<p>Audio offload features used in <code>AudioOffloadExt</code>.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="AudioOffloadFeatures.sbc">
<td><h3 id="AudioOffloadFeatures.sbc" class="add-link hide-from-toc">1</h3></td>
            <td><code>sbc</code></td>
            <td>
                <code><a class='link' href='#AudioSbcSupport'>AudioSbcSupport</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="AudioOffloadFeatures.aac">
<td><h3 id="AudioOffloadFeatures.aac" class="add-link hide-from-toc">2</h3></td>
            <td><code>aac</code></td>
            <td>
                <code><a class='link' href='#AudioAacSupport'>AudioAacSupport</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ConnectParameters [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ConnectParameters data-text="ConnectParameters"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=35)*
<p>The channel and relevant parameters for a connection.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectParameters.l2cap">
<td><h3 id="ConnectParameters.l2cap" class="add-link hide-from-toc">1</h3></td>
            <td><code>l2cap</code></td>
            <td>
                <code><a class='link' href='#L2capParameters'>L2capParameters</a></code>
            </td>
            <td><p>An L2CAP connection.</p>
</td>
        </tr>
        <tr id="ConnectParameters.rfcomm">
<td><h3 id="ConnectParameters.rfcomm" class="add-link hide-from-toc">2</h3></td>
            <td><code>rfcomm</code></td>
            <td>
                <code><a class='link' href='#RfcommParameters'>RfcommParameters</a></code>
            </td>
            <td><p>An RFCOMM connection.</p>
</td>
        </tr>
</table>

### ConnectionReceiver2_Connected_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ConnectionReceiver2_Connected_Result data-text="ConnectionReceiver2_Connected_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=239)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectionReceiver2_Connected_Result.response">
<td><h3 id="ConnectionReceiver2_Connected_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ConnectionReceiver2_Connected_Response'>ConnectionReceiver2_Connected_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionReceiver2_Connected_Result.framework_err">
<td><h3 id="ConnectionReceiver2_Connected_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DataElement [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DataElement data-text="DataElement"}
*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=19)*
<p>A DataElement is one element in a SDP record. SDP attributes and other parameters are
expresssed in DataElements.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DataElement.int8">
<td><h3 id="DataElement.int8" class="add-link hide-from-toc">1</h3></td>
            <td><code>int8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.int16">
<td><h3 id="DataElement.int16" class="add-link hide-from-toc">2</h3></td>
            <td><code>int16</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.int32">
<td><h3 id="DataElement.int32" class="add-link hide-from-toc">3</h3></td>
            <td><code>int32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.int64">
<td><h3 id="DataElement.int64" class="add-link hide-from-toc">4</h3></td>
            <td><code>int64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.uint8">
<td><h3 id="DataElement.uint8" class="add-link hide-from-toc">5</h3></td>
            <td><code>uint8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.uint16">
<td><h3 id="DataElement.uint16" class="add-link hide-from-toc">6</h3></td>
            <td><code>uint16</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.uint32">
<td><h3 id="DataElement.uint32" class="add-link hide-from-toc">7</h3></td>
            <td><code>uint32</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.uint64">
<td><h3 id="DataElement.uint64" class="add-link hide-from-toc">8</h3></td>
            <td><code>uint64</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.str">
<td><h3 id="DataElement.str" class="add-link hide-from-toc">9</h3></td>
            <td><code>str</code></td>
            <td>
                <code>vector&lt;uint8&gt;:1024</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.url">
<td><h3 id="DataElement.url" class="add-link hide-from-toc">10</h3></td>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.uuid">
<td><h3 id="DataElement.uuid" class="add-link hide-from-toc">11</h3></td>
            <td><code>uuid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.b">
<td><h3 id="DataElement.b" class="add-link hide-from-toc">12</h3></td>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.sequence">
<td><h3 id="DataElement.sequence" class="add-link hide-from-toc">13</h3></td>
            <td><code>sequence</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DataElement'>DataElement</a>?&gt;:255</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataElement.alternatives">
<td><h3 id="DataElement.alternatives" class="add-link hide-from-toc">14</h3></td>
            <td><code>alternatives</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DataElement'>DataElement</a>?&gt;:255</code>
            </td>
            <td></td>
        </tr>
</table>

### L2capParametersExt_RequestParameters_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#L2capParametersExt_RequestParameters_Result data-text="L2capParametersExt_RequestParameters_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=101)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="L2capParametersExt_RequestParameters_Result.response">
<td><h3 id="L2capParametersExt_RequestParameters_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#L2capParametersExt_RequestParameters_Response'>L2capParametersExt_RequestParameters_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="L2capParametersExt_RequestParameters_Result.framework_err">
<td><h3 id="L2capParametersExt_RequestParameters_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Profile_Advertise_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Profile_Advertise_Result data-text="Profile_Advertise_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=317)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Profile_Advertise_Result.response">
<td><h3 id="Profile_Advertise_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Profile_Advertise_Response'>Profile_Advertise_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Profile_Advertise_Result.err">
<td><h3 id="Profile_Advertise_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#ErrorCode'>ErrorCode</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Profile_Advertise_Result.framework_err">
<td><h3 id="Profile_Advertise_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Profile_ClaimSharedPsm_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Profile_ClaimSharedPsm_Result data-text="Profile_ClaimSharedPsm_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=407)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Profile_ClaimSharedPsm_Result.response">
<td><h3 id="Profile_ClaimSharedPsm_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Profile_ClaimSharedPsm_Response'>Profile_ClaimSharedPsm_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Profile_ClaimSharedPsm_Result.err">
<td><h3 id="Profile_ClaimSharedPsm_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Profile_ClaimSharedPsm_Result.framework_err">
<td><h3 id="Profile_ClaimSharedPsm_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Profile_Connect_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Profile_Connect_Result data-text="Profile_Connect_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=352)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Profile_Connect_Result.response">
<td><h3 id="Profile_Connect_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Profile_Connect_Response'>Profile_Connect_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Profile_Connect_Result.err">
<td><h3 id="Profile_Connect_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#ErrorCode'>ErrorCode</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Profile_Connect_Result.framework_err">
<td><h3 id="Profile_Connect_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ScoConnectionOnConnectionCompleteRequest [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ScoConnectionOnConnectionCompleteRequest data-text="ScoConnectionOnConnectionCompleteRequest"}
*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=129)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ScoConnectionOnConnectionCompleteRequest.connected_params">
<td><h3 id="ScoConnectionOnConnectionCompleteRequest.connected_params" class="add-link hide-from-toc">1</h3></td>
            <td><code>connected_params</code></td>
            <td>
                <code><a class='link' href='#ScoConnectionParameters'>ScoConnectionParameters</a></code>
            </td>
            <td><p>On success, contains the parameters that were used to establish the connection.</p>
</td>
        </tr>
        <tr id="ScoConnectionOnConnectionCompleteRequest.error">
<td><h3 id="ScoConnectionOnConnectionCompleteRequest.error" class="add-link hide-from-toc">2</h3></td>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#ScoErrorCode'>ScoErrorCode</a></code>
            </td>
            <td><p>On failure, specifies the reason connection establishment failed.</p>
</td>
        </tr>
</table>

### ScoConnection_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ScoConnection_Read_Result data-text="ScoConnection_Read_Result"}
*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=115)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ScoConnection_Read_Result.response">
<td><h3 id="ScoConnection_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ScoConnection_Read_Response'>ScoConnection_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ScoConnection_Read_Result.framework_err">
<td><h3 id="ScoConnection_Read_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ScoConnection_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ScoConnection_Write_Result data-text="ScoConnection_Write_Result"}
*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=126)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ScoConnection_Write_Result.response">
<td><h3 id="ScoConnection_Write_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ScoConnection_Write_Response'>ScoConnection_Write_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ScoConnection_Write_Result.framework_err">
<td><h3 id="ScoConnection_Write_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SearchResults_ServiceFound_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SearchResults_ServiceFound_Result data-text="SearchResults_ServiceFound_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=266)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SearchResults_ServiceFound_Result.response">
<td><h3 id="SearchResults_ServiceFound_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SearchResults_ServiceFound_Response'>SearchResults_ServiceFound_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SearchResults_ServiceFound_Result.framework_err">
<td><h3 id="SearchResults_ServiceFound_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="ATTR_ADDITIONAL_PROTOCOL_DESCRIPTOR_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=227">ATTR_ADDITIONAL_PROTOCOL_DESCRIPTOR_LIST</a></td>
                <td>
                    <code>13</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="ATTR_BLUETOOTH_PROFILE_DESCRIPTOR_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=232">ATTR_BLUETOOTH_PROFILE_DESCRIPTOR_LIST</a></td>
                <td>
                    <code>9</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="ATTR_BROWSE_GROUP_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=228">ATTR_BROWSE_GROUP_LIST</a></td>
                <td>
                    <code>5</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="ATTR_LANGUAGE_BASE_ATTRIBUTE_ID_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=229">ATTR_LANGUAGE_BASE_ATTRIBUTE_ID_LIST</a></td>
                <td>
                    <code>6</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="ATTR_PROTOCOL_DESCRIPTOR_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=226">ATTR_PROTOCOL_DESCRIPTOR_LIST</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="ATTR_SERVICE_AVAILABILITY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=231">ATTR_SERVICE_AVAILABILITY</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="ATTR_SERVICE_CLASS_ID_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=223">ATTR_SERVICE_CLASS_ID_LIST</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="ATTR_SERVICE_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=225">ATTR_SERVICE_ID</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="ATTR_SERVICE_INFO_TIME_TO_LIVE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=230">ATTR_SERVICE_INFO_TIME_TO_LIVE</a></td>
                <td>
                    <code>7</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="ATTR_SERVICE_RECORD_HANDLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=222">ATTR_SERVICE_RECORD_HANDLE</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Universal attribute IDs.
From the Bluetooth Specification v5.2, Vol 3, Part B</p>
</td>
        </tr>
        <tr id="ATTR_SERVICE_RECORD_STATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=224">ATTR_SERVICE_RECORD_STATE</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_ADDITIONAL_ATTRIBUTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=237">MAX_ADDITIONAL_ATTRIBUTES</a></td>
                <td>
                    <code>65023</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Maximum additional attributes as defined by the spec. All attributes
must be above 0x0200 per the Bluetooth Specfication, Ver 5.2 Vol 3, Part B,
Section 5</p>
</td>
        </tr>
        <tr id="MAX_ATTRIBUTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=248">MAX_ATTRIBUTES</a></td>
                <td>
                    <code>512</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Maximum number of attributes returned or allowed in a search request.</p>
</td>
        </tr>
        <tr id="MAX_INFORMATION_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=192">MAX_INFORMATION_COUNT</a></td>
                <td>
                    <code>85</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Maximum number of languages that are supported by SDP at the moment.</p>
</td>
        </tr>
        <tr id="MAX_SEQUENCE_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=12">MAX_SEQUENCE_LENGTH</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The maximum length that a sequence or set of alternatives supported in a
DataElement list. If a list is provided that is longer than this from a
peer, it is truncated.</p>
</td>
        </tr>
        <tr id="MAX_SERVICES_PER_ADVERTISEMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=270">MAX_SERVICES_PER_ADVERTISEMENT</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Maximum service records that can be advertised at once.</p>
</td>
        </tr>
        <tr id="MAX_STRING_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=15">MAX_STRING_LENGTH</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Maximum length of a string that is alowed in a DataElement.  If a
DataElement string longer than this is sent by a peer it will be truncated.</p>
</td>
        </tr>
        <tr id="PSM_3DSP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=71">PSM_3DSP</a></td>
                <td>
                    <code>33</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="PSM_ATT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=70">PSM_ATT</a></td>
                <td>
                    <code>31</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="PSM_AVCTP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=67">PSM_AVCTP</a></td>
                <td>
                    <code>23</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="PSM_AVCTP_BROWSE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=69">PSM_AVCTP_BROWSE</a></td>
                <td>
                    <code>27</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="PSM_AVDTP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=68">PSM_AVDTP</a></td>
                <td>
                    <code>25</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="PSM_BNEP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=64">PSM_BNEP</a></td>
                <td>
                    <code>15</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="PSM_DYNAMIC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=80">PSM_DYNAMIC</a></td>
                <td>
                    <code>65535</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Placeholder PSM value used to request a dynamic PSM. A valid dynamic PSM will be assigned to the
service during registration.
Used in DataElement as protocol parameters for L2CAP.
Note: This value is not a valid PSM in of itself, and is not defined in the Bluetooth
Assigned Numbers.</p>
</td>
        </tr>
        <tr id="PSM_HID_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=65">PSM_HID_CONTROL</a></td>
                <td>
                    <code>17</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="PSM_HID_INTERRUPT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=66">PSM_HID_INTERRUPT</a></td>
                <td>
                    <code>19</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="PSM_LE_IPSP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=72">PSM_LE_IPSP</a></td>
                <td>
                    <code>35</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="PSM_OTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=73">PSM_OTS</a></td>
                <td>
                    <code>37</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="PSM_RFCOMM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=61">PSM_RFCOMM</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="PSM_SDP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=60">PSM_SDP</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Defined PSMs from the Bluetooth Assigned Numbers
https://www.bluetooth.com/specifications/assigned-numbers/logical-link-control
Used in DataElement as protocol parameters for L2CAP.</p>
</td>
        </tr>
        <tr id="PSM_TCSBIN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=62">PSM_TCSBIN</a></td>
                <td>
                    <code>5</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="PSM_TCSBIN_CORDLESS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=63">PSM_TCSBIN_CORDLESS</a></td>
                <td>
                    <code>7</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ChannelMode">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=10">ChannelMode</a></td>
            <td>
                <code>fuchsia.bluetooth/ChannelMode</code></td>
            <td></td>
        </tr>
        <tr id="ChannelParameters">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=11">ChannelParameters</a></td>
            <td>
                <code>fuchsia.bluetooth/ChannelParameters</code></td>
            <td></td>
        </tr>
        <tr id="ProtocolDescriptorList">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=95">ProtocolDescriptorList</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_SEQUENCE_LENGTH'>MAX_SEQUENCE_LENGTH</a></code>]</td>
            <td><p>A ProtocolDescriptorList is a list of protocols in a "stack" from lowest to highest,
Specifying a specific protocol endpoint that can be connected.</p>
</td>
        </tr>
        <tr id="RfcommChannel">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=16">RfcommChannel</a></td>
            <td>
                <code>uint8</code></td>
            <td><p>The RFCOMM channel ID used when requesting to open a channel.
This is known as a ServerChannel in RFCOMM. It must be within the
range [1,30] (inclusive). See RFCOMM 5.4.</p>
</td>
        </tr>
</table>
