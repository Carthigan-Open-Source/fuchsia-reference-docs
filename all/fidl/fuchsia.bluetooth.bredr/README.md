<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.bluetooth.bredr



## **PROTOCOLS**

## AudioDirectionExt {#AudioDirectionExt}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=112)*

<p>Audio Priority Direction extension.
Used to put the channel in a mode where A2DP packets are prioritized over other packets in the
source or sink direction.</p>


### SetPriority {#AudioDirectionExt.SetPriority}



#### Request {#AudioDirectionExt.SetPriority_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>priority</code></td>
            <td>
                <code><a class='link' href='#A2dpDirectionPriority'>A2dpDirectionPriority</a></code>
            </td>
        </tr></table>


#### Response {#AudioDirectionExt.SetPriority_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AudioDirectionExt_SetPriority_Result'>AudioDirectionExt_SetPriority_Result</a></code>
            </td>
        </tr></table>

## ConnectionReceiver {#ConnectionReceiver}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=135)*

<p>Represents a service which is registered by this profile.  Closing this protocol will remove the
service registration.</p>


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
        </tr><tr>
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#Channel'>Channel</a></code>
            </td>
        </tr><tr>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolDescriptorList'>ProtocolDescriptorList</a></code>
            </td>
        </tr></table>



## L2capParametersExt {#L2capParametersExt}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=119)*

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
        </tr></table>


#### Response {#L2capParametersExt.RequestParameters_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>new</code></td>
            <td>
                <code><a class='link' href='#ChannelParameters'>ChannelParameters</a></code>
            </td>
        </tr></table>

## MockPeer {#MockPeer}
*Defined in [fuchsia.bluetooth.bredr/profile_test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile_test.fidl;l=57)*

<p><code>MockPeer</code> provides an interface for managing the lifetime of a mock peer in the piconet.
Dropping <code>MockPeer</code> will unregister the peer from the Profile Test Server database.</p>
<ul>
<li>Any launched components associated with the mock peer will be terminated.</li>
<li>Any actively connected <code>ProfileProxy</code> will be disconnected and dropped.</li>
</ul>


### ConnectProxy {#MockPeer.ConnectProxy}

<p>Connect a channel to the <a class='link' href='#fuchsia.bluetooth.bredr.Profile'>fuchsia.bluetooth.bredr.Profile</a> protocol for
manipulation of the mock peer.</p>
<p>It is valid to connect multiple proxies to a <code>MockPeer</code>.</p>
<p>This parallels the current behavior of the bluetooth profile components.
Specifically, profiles internally use the <a class='link' href='#fuchsia.bluetooth.bredr.Profile'>fuchsia.bluetooth.bredr.Profile</a>
service to register, search, and connect services. <code>ConnectProxy</code> provides a way
for the test client to do the same for a given mock peer.</p>
<p>If the <code>interface</code> is not connectable, it will be dropped with an epitaph
signaling the failure.</p>
<ul>
<li>request <code>interface</code> Interface to drive mock peer behavior.</li>
</ul>


#### Request {#MockPeer.ConnectProxy_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Profile'>Profile</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#MockPeer.ConnectProxy_Response}
&lt;EMPTY&gt;

### LaunchProfile {#MockPeer.LaunchProfile}

<p>Launch a profile specified by the <code>launch_info</code>.</p>
<ul>
<li>request <code>launch_info</code> Information about the component to be launched.</li>
</ul>
<ul>
<li>response Acknowledgement when the profile has been launched, or an error code
if the profile could not be launched</li>
</ul>


#### Request {#MockPeer.LaunchProfile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>launch_info</code></td>
            <td>
                <code><a class='link' href='#LaunchInfo'>LaunchInfo</a></code>
            </td>
        </tr></table>


#### Response {#MockPeer.LaunchProfile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#MockPeer_LaunchProfile_Result'>MockPeer_LaunchProfile_Result</a></code>
            </td>
        </tr></table>

## PeerObserver {#PeerObserver}
*Defined in [fuchsia.bluetooth.bredr/profile_test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile_test.fidl;l=21)*

<p><code>PeerObserver</code> provides the integration test client with a way to validate the
behavior of a peer in the piconet.
Dropping <code>PeerObserver</code> will stop any subsequent updates for the peer.</p>


### ComponentTerminated {#PeerObserver.ComponentTerminated}

<p>Called when a component, launched by <code>MockPeer.LaunchProfile</code>, has terminated
for any reason. <code>ComponentTerminated</code> does not provide information regarding
why a component has terminated and should not be used for debugging.</p>
<ul>
<li>request <code>component_url</code> URL of the component that has terminated.</li>
</ul>


#### Request {#PeerObserver.ComponentTerminated_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>component_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#component_url'>component_url</a></code>
            </td>
        </tr></table>


#### Response {#PeerObserver.ComponentTerminated_Response}
&lt;EMPTY&gt;

### PeerConnected {#PeerObserver.PeerConnected}

<p>Called when a peer has connected to a service.</p>
<ul>
<li>request <code>peer_id</code> The peer that connected to the service.</li>
<li>request <code>protocol</code> Contains the protocol list of the connection.</li>
</ul>


#### Request {#PeerObserver.PeerConnected_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr><tr>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolDescriptorList'>ProtocolDescriptorList</a></code>
            </td>
        </tr></table>


#### Response {#PeerObserver.PeerConnected_Response}
&lt;EMPTY&gt;

### ServiceFound {#PeerObserver.ServiceFound}

<p>The peer discovered the services of another peer in the piconet.</p>
<ul>
<li>request <code>peer_id</code> The peer the service was found on.</li>
<li>request <code>protocol</code> Includes the ProtocolDescriptorList in the service record.</li>
<li>request <code>attributes</code> Contains all attributes requested from the search that
are present on the peer record.</li>
</ul>


#### Request {#PeerObserver.ServiceFound_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr><tr>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolDescriptorList'>ProtocolDescriptorList</a></code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Attribute'>Attribute</a>&gt;[512]</code>
            </td>
        </tr></table>


#### Response {#PeerObserver.ServiceFound_Response}
&lt;EMPTY&gt;

## Profile {#Profile}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=176)*

<p>Service provides Bluetooth BR/EDR profiles a way to register a service definition, making a
profile discoverable by peers. Registered services can receive L2CAP connections made to the
advertised records, and can open new connections on peers.</p>


### Advertise {#Profile.Advertise}

<p>Register a set of services.</p>
<p>The call will resolve when the service advertisement terminates or if there was an error
when advertising.</p>
<p>These services will be discoverable via Service Discovery Protocol server.
All services advertising the same channel must be added at once - if services are already
registered on any channel advertised, registration will fail, the receiver will be closed
with ZX_ERR_ALREADY_BOUND and an error will be returned.
The ConnectionReceiver will get calls for connections to the channels included in the
<code>protocol_descriptor</code> or <code>alternative_protocol_descriptors</code> in the services advertised.
The receiver will be closed if there are any errors advertising.</p>
<p>If the advertisement cannot be made for any reason, an error of <code>INVALID_ARGUMENTS</code>
will be returned and the receiver will be closed with a suitable epitaph.</p>


#### Request {#Profile.Advertise_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>services</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ServiceDefinition'>ServiceDefinition</a>&gt;[32]</code>
            </td>
        </tr><tr>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#ChannelParameters'>ChannelParameters</a></code>
            </td>
        </tr><tr>
            <td><code>receiver</code></td>
            <td>
                <code><a class='link' href='#ConnectionReceiver'>ConnectionReceiver</a></code>
            </td>
        </tr></table>


#### Response {#Profile.Advertise_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Profile_Advertise_Result'>Profile_Advertise_Result</a></code>
            </td>
        </tr></table>

### Connect {#Profile.Connect}

<p>Connect an L2CAP or RFCOMM channel to the connected peer identified by <code>peer_id</code> using the
desired <code>connection</code> parameters listed.  Dynamic PSMs can be specified in <code>connection</code>.</p>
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
        </tr><tr>
            <td><code>connection</code></td>
            <td>
                <code><a class='link' href='#ConnectParameters'>ConnectParameters</a></code>
            </td>
        </tr></table>


#### Response {#Profile.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Profile_Connect_Result'>Profile_Connect_Result</a></code>
            </td>
        </tr></table>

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
connection will be returned with <code>receiver</code>.  Dropping <code>receiver</code> will
cancel the request.</p>


#### Request {#Profile.ConnectSco_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr><tr>
            <td><code>initiator</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>params</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ScoConnectionParameters'>ScoConnectionParameters</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>receiver</code></td>
            <td>
                <code><a class='link' href='#ScoConnectionReceiver'>ScoConnectionReceiver</a></code>
            </td>
        </tr></table>



### Search {#Profile.Search}

<p>Register a search for services on newly connected peers.  The SearchResults protocol will be
used to report results for this search.  Any service result with a service matching
<code>service_uuid</code> will be returned with the additional attributes in <code>attr_ids</code>.  If <code>attr_ids</code>
is empty, all attributes will be requested.  The additional attribute
BLUETOOTH_PROTOCOL_DESCRIPTOR_LIST is always requested.  See the Bluetooth Spec v5.2, Vol 3,
Part B, Section 5) and relevant profile specification documents.</p>


#### Request {#Profile.Search_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>service_uuid</code></td>
            <td>
                <code><a class='link' href='#ServiceClassProfileIdentifier'>ServiceClassProfileIdentifier</a></code>
            </td>
        </tr><tr>
            <td><code>attr_ids</code></td>
            <td>
                <code>vector&lt;uint16&gt;[512]</code>
            </td>
        </tr><tr>
            <td><code>results</code></td>
            <td>
                <code><a class='link' href='#SearchResults'>SearchResults</a></code>
            </td>
        </tr></table>



## ProfileTest {#ProfileTest}
*Defined in [fuchsia.bluetooth.bredr/profile_test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile_test.fidl;l=93)*

<p>The <code>ProfileTest</code> interface should be used to validate behavior of Bluetooth Profiles
that use the <a class='link' href='#fuchsia.bluetooth.bredr.Profile'>fuchsia.bluetooth.bredr.Profile</a> service.</p>
<p>The ProfileTest interface is used to create and manage fake peers.
A mock piconet is created in which registered peers can discover and interact with
each other.</p>


### RegisterPeer {#ProfileTest.RegisterPeer}

<p>Creates a new fake peer in the Profile Test Server database. An empty response is
sent to indicate when registration is complete.</p>
<p>Use the provided <a class='link' href='#PeerObserver'>PeerObserver</a> interface to observe behavior of the registered peer.
Dropping the <code>observer</code> will cease the updates from the server for the associated peer.</p>
<p>If registration is unsuccessful, the <code>peer</code> and <code>observer</code> will be closed.</p>
<ul>
<li>request <code>peer_id</code> Identifier for the created peer.</li>
<li>request <code>peer</code> Handle that can be used to drive peer behavior using the
<a class='link' href='#fuchsia.blueooth.bredr.MockPeer'>fuchsia.blueooth.bredr.MockPeer</a> interface.</li>
<li>request <code>observer</code> Relay for communicating updates from the mock peer.</li>
</ul>


#### Request {#ProfileTest.RegisterPeer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr><tr>
            <td><code>peer</code></td>
            <td>
                <code>request&lt;<a class='link' href='#MockPeer'>MockPeer</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>observer</code></td>
            <td>
                <code><a class='link' href='#PeerObserver'>PeerObserver</a></code>
            </td>
        </tr></table>


#### Response {#ProfileTest.RegisterPeer_Response}
&lt;EMPTY&gt;

## ScoConnectionReceiver {#ScoConnectionReceiver}
*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=105)*

<p>Represents an active synchronous connection request by a profile.
Either <code>Connected()</code> or <code>Error()</code> will be called and then server will close the protocol.</p>


### Connected {#ScoConnectionReceiver.Connected}

<p>Called upon successful connection establishment. <code>params</code> contains the
parameters that were used to establish the connection.</p>


#### Request {#ScoConnectionReceiver.Connected_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>connection</code></td>
            <td>
                <code><a class='link' href='#ScoConnection'>ScoConnection</a></code>
            </td>
        </tr><tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#ScoConnectionParameters'>ScoConnectionParameters</a></code>
            </td>
        </tr></table>



### Error {#ScoConnectionReceiver.Error}

<p>Called when connection establishment fails or is cancelled by the host.</p>


#### Request {#ScoConnectionReceiver.Error_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#ScoErrorCode'>ScoErrorCode</a></code>
            </td>
        </tr></table>



## SearchResults {#SearchResults}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=152)*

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
        </tr><tr>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolDescriptorList'>ProtocolDescriptorList</a></code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Attribute'>Attribute</a>&gt;[512]</code>
            </td>
        </tr></table>


#### Response {#SearchResults.ServiceFound_Response}
&lt;EMPTY&gt;



## **STRUCTS**

### Attribute  {#Attribute data-text="Attribute"}
*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=197)*

<p>A generic attribute, used for protocol information;</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Attribute.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Attribute.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#DataElement'>DataElement</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AudioDirectionExt_SetPriority_Response  {#AudioDirectionExt_SetPriority_Response data-text="AudioDirectionExt_SetPriority_Response"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=115)*




&lt;EMPTY&gt;

### MockPeer_LaunchProfile_Response  {#MockPeer_LaunchProfile_Response data-text="MockPeer_LaunchProfile_Response"}
*Defined in [fuchsia.bluetooth.bredr/profile_test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile_test.fidl;l=83)*




&lt;EMPTY&gt;

### ProfileDescriptor  {#ProfileDescriptor data-text="ProfileDescriptor"}
*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=166)*

<p>A description of a profile that this service conforms to.
See Bluetooth Specification v5.2 Vol 3, Part B, Section 5.1.11</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProfileDescriptor.profile_id">
            <td><code>profile_id</code></td>
            <td>
                <code><a class='link' href='#ServiceClassProfileIdentifier'>ServiceClassProfileIdentifier</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ProfileDescriptor.major_version">
            <td><code>major_version</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ProfileDescriptor.minor_version">
            <td><code>minor_version</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Profile_Advertise_Response  {#Profile_Advertise_Response data-text="Profile_Advertise_Response"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=196)*




&lt;EMPTY&gt;

### Profile_Connect_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Profile_Connect_Response data-text="Profile_Connect_Response"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=218)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Profile_Connect_Response.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#Channel'>Channel</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ProtocolDescriptor  {#ProtocolDescriptor data-text="ProtocolDescriptor"}
*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=77)*

<p>Identifies a communications protocol along with protocol-specific parameters.
Usually used to describe a protocol endpoint in a ProtocolDescriptorList</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProtocolDescriptor.protocol">
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolIdentifier'>ProtocolIdentifier</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ProtocolDescriptor.params">
            <td><code>params</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DataElement'>DataElement</a>&gt;[255]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### A2dpDirectionPriority [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#A2dpDirectionPriority}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=103)*

<p>A2DP packet priority used in <code>AudioDirectionExt</code>. <code>NORMAL</code> should be used whenever audio is not
streaming, and <code>SOURCE</code>/<code>SINK</code> should match the direction audio is being streamed.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="A2dpDirectionPriority.NORMAL">
            <td><code>NORMAL</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="A2dpDirectionPriority.SOURCE">
            <td><code>SOURCE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="A2dpDirectionPriority.SINK">
            <td><code>SINK</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### ChannelMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ChannelMode}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=53)*

<p>Used to specify preferred and accepted L2CAP channel modes.  If the peer rejects a non-BASIC
mode, the Bluetooth system will attempt to open the channel in BASIC mode instead.  For a
description of each mode, see Bluetooth Spec v5.2, Vol 3, Part A, Sec 2.4.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ChannelMode.BASIC">
            <td><code>BASIC</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ChannelMode.ENHANCED_RETRANSMISSION">
            <td><code>ENHANCED_RETRANSMISSION</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### CodingFormat [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CodingFormat}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=29)*

<p>The coding format used for synchronous connection data.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CodingFormat.MULAW">
            <td><code>MULAW</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="CodingFormat.ALAW">
            <td><code>ALAW</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="CodingFormat.CVSD">
            <td><code>CVSD</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="CodingFormat.TRANSPARENT">
            <td><code>TRANSPARENT</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="CodingFormat.LINEAR_PCM">
            <td><code>LINEAR_PCM</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="CodingFormat.MSBC">
            <td><code>MSBC</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr></table>

### DataPath [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DataPath}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=40)*

<p>Indicates the audio transport that should be used for the data on a synchronous
connection.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DataPath.HOST">
            <td><code>HOST</code></td>
            <td><code>1</code></td>
            <td><p>The HCI transport.</p>

</td>
        </tr><tr id="DataPath.OFFLOAD">
            <td><code>OFFLOAD</code></td>
            <td><code>2</code></td>
            <td><p>Transport audio data directly between the controller and the audio hardware.</p>

</td>
        </tr><tr id="DataPath.TEST">
            <td><code>TEST</code></td>
            <td><code>3</code></td>
            <td><p>The audio test mode transport. See Core Spec v5.2, Vol 4, Part E, Section 7.6.2 for details.</p>

</td>
        </tr></table>

### HfpParameterSet [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#HfpParameterSet}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=17)*

<p>Codec parameter sets defined in the Hands-Free Profile specification (v1.8, section 5.7).</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="HfpParameterSet.MSBC_T1">
            <td><code>MSBC_T1</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="HfpParameterSet.MSBC_T2">
            <td><code>MSBC_T2</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="HfpParameterSet.CVSD_S1">
            <td><code>CVSD_S1</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="HfpParameterSet.CVSD_S2">
            <td><code>CVSD_S2</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="HfpParameterSet.CVSD_S3">
            <td><code>CVSD_S3</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="HfpParameterSet.CVSD_S4">
            <td><code>CVSD_S4</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="HfpParameterSet.CVSD_D0">
            <td><code>CVSD_D0</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="HfpParameterSet.CVSD_D1">
            <td><code>CVSD_D1</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr></table>

### ProtocolIdentifier [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ProtocolIdentifier}
Type: <code>uint16</code>

*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=40)*

<p>Defined Protocol Identifiers for the Protocol Descriptor
We intentionally omit deprecated profile identifiers.
From Bluetooth Assigned Numbers:
https://www.bluetooth.com/specifications/assigned-numbers/service-discovery</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ProtocolIdentifier.SDP">
            <td><code>SDP</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.RFCOMM">
            <td><code>RFCOMM</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.ATT">
            <td><code>ATT</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.OBEX">
            <td><code>OBEX</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.BNEP">
            <td><code>BNEP</code></td>
            <td><code>15</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.HIDP">
            <td><code>HIDP</code></td>
            <td><code>17</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.HARDCOPY_CONTROL_CHANNEL">
            <td><code>HARDCOPY_CONTROL_CHANNEL</code></td>
            <td><code>18</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.HARDCOPY_DATA_CHANNEL">
            <td><code>HARDCOPY_DATA_CHANNEL</code></td>
            <td><code>20</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.HARDCOPY_NOTIFICATION">
            <td><code>HARDCOPY_NOTIFICATION</code></td>
            <td><code>22</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.AVCTP">
            <td><code>AVCTP</code></td>
            <td><code>23</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.AVDTP">
            <td><code>AVDTP</code></td>
            <td><code>25</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.MCAP_CONTROL_CHANNEL">
            <td><code>MCAP_CONTROL_CHANNEL</code></td>
            <td><code>30</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.MCAP_DATA_CHANNEL">
            <td><code>MCAP_DATA_CHANNEL</code></td>
            <td><code>31</code></td>
            <td>
</td>
        </tr><tr id="ProtocolIdentifier.L2CAP">
            <td><code>L2CAP</code></td>
            <td><code>256</code></td>
            <td>
</td>
        </tr></table>

### ScoErrorCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ScoErrorCode}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ScoErrorCode.FAILURE">
            <td><code>FAILURE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ScoErrorCode.CANCELLED">
            <td><code>CANCELLED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ScoErrorCode.INVALID_ARGUMENTS">
            <td><code>INVALID_ARGUMENTS</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ScoErrorCode.PARAMETERS_REJECTED">
            <td><code>PARAMETERS_REJECTED</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### ServiceClassProfileIdentifier [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ServiceClassProfileIdentifier}
Type: <code>uint16</code>

*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=91)*

<p>Identifiers that are valid for Bluetooth Classes / Profiles.
We intentionally omit classes and profile IDs that are unsupported, deprecated,
or reserved for use by Fuchsia Bluetooth.
These numbers are sourced from the Bluetooth Assigned Numbers for SDP.
https://www.bluetooth.com/specifications/assigned-numbers/service-discovery</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ServiceClassProfileIdentifier.SERIAL_PORT">
            <td><code>SERIAL_PORT</code></td>
            <td><code>4353</code></td>
            <td><p>Serial Port Profile (SPP)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.DIALUP_NETWORKING">
            <td><code>DIALUP_NETWORKING</code></td>
            <td><code>4355</code></td>
            <td><p>Dial-up Networking Profile (DUN)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.OBEX_OBJECT_PUSH">
            <td><code>OBEX_OBJECT_PUSH</code></td>
            <td><code>4357</code></td>
            <td><p>Object Push Profile (OPP)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.OPEX_FILE_TRANSFER">
            <td><code>OPEX_FILE_TRANSFER</code></td>
            <td><code>4358</code></td>
            <td><p>File Transfer Profile (FTP)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.HEADSET">
            <td><code>HEADSET</code></td>
            <td><code>4360</code></td>
            <td><p>Headset Profile (HSP)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.HEADSET_AUDIO_GATEWAY">
            <td><code>HEADSET_AUDIO_GATEWAY</code></td>
            <td><code>4370</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.HEADSET_HS">
            <td><code>HEADSET_HS</code></td>
            <td><code>4401</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.AUDIO_SOURCE">
            <td><code>AUDIO_SOURCE</code></td>
            <td><code>4362</code></td>
            <td><p>Advanced Audio Distribution Profile (A2DP)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.AUDIO_SINK">
            <td><code>AUDIO_SINK</code></td>
            <td><code>4363</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.ADVANCED_AUDIO_DISTRIBUTION">
            <td><code>ADVANCED_AUDIO_DISTRIBUTION</code></td>
            <td><code>4365</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.AV_REMOTE_CONTROL_TARGET">
            <td><code>AV_REMOTE_CONTROL_TARGET</code></td>
            <td><code>4364</code></td>
            <td><p>Audio/Video Remote Control Profile (AVRCP)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.AV_REMOTE_CONTROL">
            <td><code>AV_REMOTE_CONTROL</code></td>
            <td><code>4366</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.AV_REMOTE_CONTROL_CONTROLLER">
            <td><code>AV_REMOTE_CONTROL_CONTROLLER</code></td>
            <td><code>4367</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.PANU">
            <td><code>PANU</code></td>
            <td><code>4373</code></td>
            <td><p>Personal Area Networking (PAN)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.NAP">
            <td><code>NAP</code></td>
            <td><code>4374</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.GN">
            <td><code>GN</code></td>
            <td><code>4375</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.HANDSFREE">
            <td><code>HANDSFREE</code></td>
            <td><code>4382</code></td>
            <td><p>Hands-Free Profile (HFP)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.HANDSFREE_AUDIO_GATEWAY">
            <td><code>HANDSFREE_AUDIO_GATEWAY</code></td>
            <td><code>4383</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.SIM_ACCESS">
            <td><code>SIM_ACCESS</code></td>
            <td><code>4397</code></td>
            <td><p>Sim Access Profile (SAP)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.PHONEBOOK_PCE">
            <td><code>PHONEBOOK_PCE</code></td>
            <td><code>4398</code></td>
            <td><p>Phonebook Access Profile (PBAP)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.PHONEBOOK_PSE">
            <td><code>PHONEBOOK_PSE</code></td>
            <td><code>4399</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.PHONEBOOK">
            <td><code>PHONEBOOK</code></td>
            <td><code>4400</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.MESSAGE_ACCESS_SERVER">
            <td><code>MESSAGE_ACCESS_SERVER</code></td>
            <td><code>4402</code></td>
            <td><p>Message Access Profile (MAP)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.MESSAGE_NOTIFICATION_SERVER">
            <td><code>MESSAGE_NOTIFICATION_SERVER</code></td>
            <td><code>4403</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.MESSAGE_ACCESS_PROFILE">
            <td><code>MESSAGE_ACCESS_PROFILE</code></td>
            <td><code>4404</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.MPS_PROFILE">
            <td><code>MPS_PROFILE</code></td>
            <td><code>4410</code></td>
            <td><p>Multi-Profile Specification (MPS)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.MPS_CLASS">
            <td><code>MPS_CLASS</code></td>
            <td><code>4411</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.PNP_INFORMATION">
            <td><code>PNP_INFORMATION</code></td>
            <td><code>4608</code></td>
            <td><p>Device Identification Profile (DI)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.GENERIC_NETWORKING">
            <td><code>GENERIC_NETWORKING</code></td>
            <td><code>4609</code></td>
            <td><p>Generic Networking</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.GENERIC_FILE_TRANSFER">
            <td><code>GENERIC_FILE_TRANSFER</code></td>
            <td><code>4610</code></td>
            <td><p>Generic File Transfer</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.GENERIC_AUDIO">
            <td><code>GENERIC_AUDIO</code></td>
            <td><code>4611</code></td>
            <td><p>Generic Audio</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.GENERIC_TELEPHONY">
            <td><code>GENERIC_TELEPHONY</code></td>
            <td><code>4612</code></td>
            <td><p>Generic Telephony</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.VIDEO_SOURCE">
            <td><code>VIDEO_SOURCE</code></td>
            <td><code>4867</code></td>
            <td><p>Video Distribution Profile (VDP)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.VIDEO_SINK">
            <td><code>VIDEO_SINK</code></td>
            <td><code>4868</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.VIDEO_DISTRIBUTION">
            <td><code>VIDEO_DISTRIBUTION</code></td>
            <td><code>4869</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.HDP">
            <td><code>HDP</code></td>
            <td><code>5120</code></td>
            <td><p>Health Device Profile (HDP)</p>

</td>
        </tr><tr id="ServiceClassProfileIdentifier.HDP_SOURCE">
            <td><code>HDP_SOURCE</code></td>
            <td><code>5121</code></td>
            <td>
</td>
        </tr><tr id="ServiceClassProfileIdentifier.HDP_SINK">
            <td><code>HDP_SINK</code></td>
            <td><code>5122</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### Channel [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Channel data-text="Channel"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=80)*

<p>A channel opened to a peer.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Channel.socket">
            <td>1</td>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Socket interface for sending/receiving SDUs on the channel.
Always present.</p>

</td>
        </tr><tr id="Channel.channel_mode">
            <td>2</td>
            <td><code>channel_mode</code></td>
            <td>
                <code><a class='link' href='#ChannelMode'>ChannelMode</a></code>
            </td>
            <td><p>Channel mode accepted by the peer.
Always present.</p>

</td>
        </tr><tr id="Channel.max_tx_sdu_size">
            <td>3</td>
            <td><code>max_tx_sdu_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Maximum SDU size the peer is capable of accepting.
Always present.</p>

</td>
        </tr><tr id="Channel.ext_direction">
            <td>4</td>
            <td><code>ext_direction</code></td>
            <td>
                <code><a class='link' href='#AudioDirectionExt'>AudioDirectionExt</a></code>
            </td>
            <td><p>Audio Direction priority extension. See <code>AudioDirectionExt</code>.
Present only if supported by the host.</p>

</td>
        </tr><tr id="Channel.flush_timeout">
            <td>5</td>
            <td><code>flush_timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Channel.ext_l2cap">
            <td>6</td>
            <td><code>ext_l2cap</code></td>
            <td>
                <code><a class='link' href='#L2capParametersExt'>L2capParametersExt</a></code>
            </td>
            <td><p>L2CAP parameter extension. See <code>L2capParametersExt</code>.
Always present for L2CAP Channels, never present for other Channels.</p>

</td>
        </tr></table>

### ChannelParameters  {#ChannelParameters data-text="ChannelParameters"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=59)*

<p>Used to specify preferred L2CAP channel parameters.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ChannelParameters.channel_mode">
            <td>1</td>
            <td><code>channel_mode</code></td>
            <td>
                <code><a class='link' href='#ChannelMode'>ChannelMode</a></code>
            </td>
            <td><p>Optional. If not provided, BASIC will be used.</p>

</td>
        </tr><tr id="ChannelParameters.max_rx_sdu_size">
            <td>2</td>
            <td><code>max_rx_sdu_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Maximum SDU size this profile is capable of accepting. Must be &gt;= 48.  Optional. If not
provided, the size will be determined by the Bluetooth system.  No guarantees are given
regarding the size selected.</p>

</td>
        </tr><tr id="ChannelParameters.security_requirements">
            <td>3</td>
            <td><code>security_requirements</code></td>
            <td>
                <code><a class='link' href='#SecurityRequirements'>SecurityRequirements</a></code>
            </td>
            <td><p>Minimum security requirements a link must have before this channel can be created.
The requirements provided here will be attempted with the peer before the channel is
established. If a peer cannot provide the requirements, the channel is closed.
Optional. If not provided, then the only security property guaranteed is encryption.</p>

</td>
        </tr><tr id="ChannelParameters.flush_timeout">
            <td>4</td>
            <td><code>flush_timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The flush timeout indicates the maximum amount of time a data packet should be buffered
in the controller before it is dropped. A flush timeout of infinity can be used to mark
packets as flushable without any particular flush timeout.
Range: 1ms - 1,279ms (or ∞). Rounded down.
Optional. If not provided, no flush timeout and packets are not flushable.</p>

</td>
        </tr></table>

### Information  {#Information data-text="Information"}


*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=180)*

<p>Human-readable information about a service. Strings are encoded in UTF-8.
See Bluetooth Specification v5.2 Vol 3, Part B, Sections 5.1.15 through 5.1.17</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Information.language">
            <td>1</td>
            <td><code>language</code></td>
            <td>
                <code>string[2]</code>
            </td>
            <td><p>Language that the other fields in this table are in.
Must be two characters long and a valid ICO 639:1988 identifier.
Must be present.</p>

</td>
        </tr><tr id="Information.name">
            <td>2</td>
            <td><code>name</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>Service name</p>

</td>
        </tr><tr id="Information.description">
            <td>3</td>
            <td><code>description</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>A human-readable description</p>

</td>
        </tr><tr id="Information.provider">
            <td>4</td>
            <td><code>provider</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The provider of this service (person or organization)</p>

</td>
        </tr></table>

### L2capParameters  {#L2capParameters data-text="L2capParameters"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=21)*

<p>The parameters associated with a connection over the L2CAP protocol.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="L2capParameters.psm">
            <td>1</td>
            <td><code>psm</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Required. Dynamic PSM for the connection. See the defined PSMs in <code>service.fidl</code>.</p>

</td>
        </tr><tr id="L2capParameters.parameters">
            <td>2</td>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#ChannelParameters'>ChannelParameters</a></code>
            </td>
            <td><p>Optional. L2CAP channel parameters.</p>

</td>
        </tr></table>

### LaunchInfo  {#LaunchInfo data-text="LaunchInfo"}


*Defined in [fuchsia.bluetooth.bredr/profile_test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile_test.fidl;l=10)*

<p>Information used to launch a profile component.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="LaunchInfo.component_url">
            <td>1</td>
            <td><code>component_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#component_url'>component_url</a></code>
            </td>
            <td><p>Required. The location from which to retrieve this component.</p>

</td>
        </tr><tr id="LaunchInfo.arguments">
            <td>2</td>
            <td><code>arguments</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>Optional. The arguments to be provided to the component.</p>

</td>
        </tr></table>

### RfcommParameters  {#RfcommParameters data-text="RfcommParameters"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=15)*

<p>The parameters associated with a connection over the RFCOMM protocol.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="RfcommParameters.channel">
            <td>1</td>
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#RfcommChannel'>RfcommChannel</a></code>
            </td>
            <td><p>Required. RFCOMM channel for the connection.</p>

</td>
        </tr></table>

### ScoConnection [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ScoConnection data-text="ScoConnection"}


*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=96)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ScoConnection.socket">
            <td>1</td>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Socket for transmitting/receiving data over the synchronous connection.
Closing the socket will close the connection.
If audio is offloaded, data written to the socket will be dropped and reads will fail.</p>

</td>
        </tr></table>

### ScoConnectionParameters  {#ScoConnectionParameters data-text="ScoConnectionParameters"}


*Defined in [fuchsia.bluetooth.bredr/sco.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/sco.fidl;l=52)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ScoConnectionParameters.parameter_set">
            <td>1</td>
            <td><code>parameter_set</code></td>
            <td>
                <code><a class='link' href='#HfpParameterSet'>HfpParameterSet</a></code>
            </td>
            <td><p>Set of SCO parameters from the Hands-Free Profile specification.
Required.</p>

</td>
        </tr><tr id="ScoConnectionParameters.air_coding_format">
            <td>2</td>
            <td><code>air_coding_format</code></td>
            <td>
                <code><a class='link' href='#CodingFormat'>CodingFormat</a></code>
            </td>
            <td><p>The over-the-air coding format used for transmitted and received data.
Required.</p>

</td>
        </tr><tr id="ScoConnectionParameters.air_frame_size">
            <td>3</td>
            <td><code>air_frame_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Frame size produced by the codec in the context of over-the-air coding.
Required.</p>

</td>
        </tr><tr id="ScoConnectionParameters.io_bandwidth">
            <td>4</td>
            <td><code>io_bandwidth</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Host-controller data rate in bytes/second.
Required.</p>

</td>
        </tr><tr id="ScoConnectionParameters.io_coding_format">
            <td>5</td>
            <td><code>io_coding_format</code></td>
            <td>
                <code><a class='link' href='#CodingFormat'>CodingFormat</a></code>
            </td>
            <td><p>The coding format used over the transport.
Required.</p>

</td>
        </tr><tr id="ScoConnectionParameters.io_frame_size">
            <td>6</td>
            <td><code>io_frame_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The number of bits in each sample/frame of data.
Required.</p>

</td>
        </tr><tr id="ScoConnectionParameters.io_pcm_data_format">
            <td>7</td>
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
        </tr><tr id="ScoConnectionParameters.io_pcm_sample_payload_msb_position">
            <td>8</td>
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
        </tr><tr id="ScoConnectionParameters.path">
            <td>9</td>
            <td><code>path</code></td>
            <td>
                <code><a class='link' href='#DataPath'>DataPath</a></code>
            </td>
            <td><p>The data transport.
Required.</p>

</td>
        </tr></table>

### SecurityRequirements  {#SecurityRequirements data-text="SecurityRequirements"}


*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=39)*

<p>Authentication and permission requirements to access an advertised service.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="SecurityRequirements.authentication_required">
            <td>1</td>
            <td><code>authentication_required</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If present and true, the physical link must be authenticated with man-in-the-middle attack
protection to access this service.  If missing, authentication is not required.</p>

</td>
        </tr><tr id="SecurityRequirements.secure_connections_required">
            <td>2</td>
            <td><code>secure_connections_required</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If present and true, the physical link must be encrypted with a Secure Connections key to
access this service if the host is capable.  Advertisement will fail if the host does not
support Secure Connections.  See Bluetooth Spec v5.2, Vol 3, Part C, Sec 5.2.2.8.</p>

</td>
        </tr></table>

### ServiceDefinition  {#ServiceDefinition data-text="ServiceDefinition"}


*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=222)*

<p>Definition for a service that is to be advertised as available via Bluetooth BR/EDR.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ServiceDefinition.service_class_uuids">
            <td>1</td>
            <td><code>service_class_uuids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a>&gt;[255]</code>
            </td>
            <td><p>UUIDs of service classes that this service record conforms to.
This field is required - all advertised services must have at least one service class.</p>

</td>
        </tr><tr id="ServiceDefinition.protocol_descriptor_list">
            <td>2</td>
            <td><code>protocol_descriptor_list</code></td>
            <td>
                <code><a class='link' href='#ProtocolDescriptorList'>ProtocolDescriptorList</a></code>
            </td>
            <td><p>Specification for the primary protocol that can be used to gain access to this
service, with their protocol-specific identifiers.
This is ordered from lowest level (typically L2CAP) to highest.</p>

</td>
        </tr><tr id="ServiceDefinition.additional_protocol_descriptor_lists">
            <td>3</td>
            <td><code>additional_protocol_descriptor_lists</code></td>
            <td>
                <code>vector&lt;vector&lt;<a class='link' href='#ProtocolDescriptor'>ProtocolDescriptor</a>&gt;&gt;[255]</code>
            </td>
            <td><p>Additional protocol descriptor lists, if the service requires more channels
in addition to the main service.</p>

</td>
        </tr><tr id="ServiceDefinition.profile_descriptors">
            <td>4</td>
            <td><code>profile_descriptors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProfileDescriptor'>ProfileDescriptor</a>&gt;[255]</code>
            </td>
            <td><p>Bluetooth profiles that are supported by this service.</p>

</td>
        </tr><tr id="ServiceDefinition.information">
            <td>5</td>
            <td><code>information</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Information'>Information</a>&gt;[85]</code>
            </td>
            <td><p>Human-readable service information, in one or more languages.
The first set of information is considered the primary language.</p>

</td>
        </tr><tr id="ServiceDefinition.additional_attributes">
            <td>6</td>
            <td><code>additional_attributes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Attribute'>Attribute</a>&gt;[65023]</code>
            </td>
            <td><p>Additional attributes to be included in the Service Definition for specific
services or profiles.
All of these attributes should have an Attribute ID above 0x0200.</p>

</td>
        </tr></table>



## **UNIONS**

### AudioDirectionExt_SetPriority_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AudioDirectionExt_SetPriority_Result data-text="AudioDirectionExt_SetPriority_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=115)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AudioDirectionExt_SetPriority_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AudioDirectionExt_SetPriority_Response'>AudioDirectionExt_SetPriority_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AudioDirectionExt_SetPriority_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#ErrorCode'>ErrorCode</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ConnectParameters [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ConnectParameters data-text="ConnectParameters"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=30)*

<p>The channel and relevant parameters for a connection.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ConnectParameters.l2cap">
            <td>1</td>
            <td><code>l2cap</code></td>
            <td>
                <code><a class='link' href='#L2capParameters'>L2capParameters</a></code>
            </td>
            <td><p>An L2CAP connection.</p>

</td>
        </tr><tr id="ConnectParameters.rfcomm">
            <td>2</td>
            <td><code>rfcomm</code></td>
            <td>
                <code><a class='link' href='#RfcommParameters'>RfcommParameters</a></code>
            </td>
            <td><p>An RFCOMM connection.</p>

</td>
        </tr></table>

### DataElement [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DataElement data-text="DataElement"}
*Defined in [fuchsia.bluetooth.bredr/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=19)*

<p>A DataElement is one element in a SDP record. SDP attributes and other parameters are
expresssed in DataElements.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DataElement.int8">
            <td>1</td>
            <td><code>int8</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.int16">
            <td>2</td>
            <td><code>int16</code></td>
            <td>
                <code>int16</code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.int32">
            <td>3</td>
            <td><code>int32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.int64">
            <td>4</td>
            <td><code>int64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.uint8">
            <td>5</td>
            <td><code>uint8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.uint16">
            <td>6</td>
            <td><code>uint16</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.uint32">
            <td>7</td>
            <td><code>uint32</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.uint64">
            <td>8</td>
            <td><code>uint64</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.str">
            <td>9</td>
            <td><code>str</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.url">
            <td>10</td>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.uuid">
            <td>11</td>
            <td><code>uuid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.b">
            <td>12</td>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.sequence">
            <td>13</td>
            <td><code>sequence</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DataElement'>DataElement</a>&gt;[255]</code>
            </td>
            <td>
</td>
        </tr><tr id="DataElement.alternatives">
            <td>14</td>
            <td><code>alternatives</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DataElement'>DataElement</a>&gt;[255]</code>
            </td>
            <td>
</td>
        </tr></table>

### MockPeer_LaunchProfile_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#MockPeer_LaunchProfile_Result data-text="MockPeer_LaunchProfile_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile_test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile_test.fidl;l=83)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="MockPeer_LaunchProfile_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#MockPeer_LaunchProfile_Response'>MockPeer_LaunchProfile_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="MockPeer_LaunchProfile_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#ErrorCode'>ErrorCode</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Profile_Advertise_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Profile_Advertise_Result data-text="Profile_Advertise_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=196)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Profile_Advertise_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Profile_Advertise_Response'>Profile_Advertise_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Profile_Advertise_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#ErrorCode'>ErrorCode</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Profile_Connect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Profile_Connect_Result data-text="Profile_Connect_Result"}
*Defined in [fuchsia.bluetooth.bredr/profile.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=218)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Profile_Connect_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Profile_Connect_Response'>Profile_Connect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Profile_Connect_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#ErrorCode'>ErrorCode</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="ATTR_ADDITIONAL_PROTOCOL_DESCRIPTOR_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=209">ATTR_ADDITIONAL_PROTOCOL_DESCRIPTOR_LIST</a></td>
            <td>
                    <code>13</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="ATTR_BLUETOOTH_PROFILE_DESCRIPTOR_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=214">ATTR_BLUETOOTH_PROFILE_DESCRIPTOR_LIST</a></td>
            <td>
                    <code>9</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="ATTR_BROWSE_GROUP_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=210">ATTR_BROWSE_GROUP_LIST</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="ATTR_LANGUAGE_BASE_ATTRIBUTE_ID_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=211">ATTR_LANGUAGE_BASE_ATTRIBUTE_ID_LIST</a></td>
            <td>
                    <code>6</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="ATTR_PROTOCOL_DESCRIPTOR_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=208">ATTR_PROTOCOL_DESCRIPTOR_LIST</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="ATTR_SERVICE_AVAILABILITY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=213">ATTR_SERVICE_AVAILABILITY</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="ATTR_SERVICE_CLASS_ID_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=205">ATTR_SERVICE_CLASS_ID_LIST</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="ATTR_SERVICE_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=207">ATTR_SERVICE_ID</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="ATTR_SERVICE_INFO_TIME_TO_LIVE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=212">ATTR_SERVICE_INFO_TIME_TO_LIVE</a></td>
            <td>
                    <code>7</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="ATTR_SERVICE_RECORD_HANDLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=204">ATTR_SERVICE_RECORD_HANDLE</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Universal attribute IDs.
From the Bluetooth Specification v5.2, Vol 3, Part B</p>

</td>
        </tr>
    <tr id="ATTR_SERVICE_RECORD_STATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=206">ATTR_SERVICE_RECORD_STATE</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_ADDITIONAL_ATTRIBUTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=219">MAX_ADDITIONAL_ATTRIBUTES</a></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=148">MAX_ATTRIBUTES</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Maximum number of attributes returned or allowed in a search request.</p>

</td>
        </tr>
    <tr id="MAX_INFORMATION_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=176">MAX_INFORMATION_COUNT</a></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=170">MAX_SERVICES_PER_ADVERTISEMENT</a></td>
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
            <td>
</td>
        </tr>
    <tr id="PSM_ATT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=70">PSM_ATT</a></td>
            <td>
                    <code>31</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="PSM_AVCTP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=67">PSM_AVCTP</a></td>
            <td>
                    <code>23</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="PSM_AVCTP_BROWSE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=69">PSM_AVCTP_BROWSE</a></td>
            <td>
                    <code>27</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="PSM_AVDTP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=68">PSM_AVDTP</a></td>
            <td>
                    <code>25</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="PSM_BNEP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=64">PSM_BNEP</a></td>
            <td>
                    <code>15</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="PSM_HID_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=65">PSM_HID_CONTROL</a></td>
            <td>
                    <code>17</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="PSM_HID_INTERRUPT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=66">PSM_HID_INTERRUPT</a></td>
            <td>
                    <code>19</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="PSM_LE_IPSP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=72">PSM_LE_IPSP</a></td>
            <td>
                    <code>35</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="PSM_OTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=73">PSM_OTS</a></td>
            <td>
                    <code>37</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="PSM_RFCOMM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=61">PSM_RFCOMM</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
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
            <td>
</td>
        </tr>
    <tr id="PSM_TCSBIN_CORDLESS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=63">PSM_TCSBIN_CORDLESS</a></td>
            <td>
                    <code>7</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ProtocolDescriptorList">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/service.fidl;l=84">ProtocolDescriptorList</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_SEQUENCE_LENGTH'>MAX_SEQUENCE_LENGTH</a></code>]</td>
            <td><p>A ProtocolDescriptorList is a list of protocols in a &quot;stack&quot; from lowest to highest,
Specifying a specific protocol endpoint that can be connected.</p>

</td>
        </tr><tr id="RfcommChannel">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.bredr/profile.fidl;l=12">RfcommChannel</a></td>
            <td>
                <code>uint8</code></td>
            <td><p>The RFCOMM channel ID used when requesting to open a channel.
This is known as a ServerChannel in RFCOMM. It must be within the
range [1,30] (inclusive). See RFCOMM 5.4.</p>

</td>
        </tr></table>

