[TOC]

# fuchsia.bluetooth.sys


## **PROTOCOLS**

## Access {#Access}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=49)*

<p>Protocol that abstracts the operational modes and procedures defined in the Bluetooth Generic
Access Profile (see Core Specification v5.1, Vol 3, Part C).</p>
<p>The procedures under this protocol apply to the system as a whole. The Bluetooth controller that
plays an active role in these procedures can be managed using the HostWatcher protocol.</p>
<p>The procedures initiated by an Access protocol instance are terminated when the underlying
channel is closed.</p>

### Connect {#fuchsia.bluetooth.sys/Access.Connect}

<p>Initiate a connection to the peer with the given <code>id</code>. This method connects both BR/EDR and
LE transports depending on the technologies that the peer is known to support.</p>
<ul>
<li>request <code>id</code> The id of the peer to connect.</li>
</ul>
<ul>
<li>error Reports <code>Error.FAILED</code> if a connection to the peer cannot be initiated.</li>
<li>error Reports <code>Error.PEER_NOT_FOUND</code> if <code>id</code> is not recognized.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Access_Connect_Result'>Access_Connect_Result</a></code>
            </td>
        </tr></table>

### Disconnect {#fuchsia.bluetooth.sys/Access.Disconnect}

<p>Disconnect all logical links to the peer with the given <code>id</code>. This includes LE and
BR/EDR links that have been initiated using all Access and fuchsia.bluetooth.le protocol
instances.</p>
<ul>
<li>request <code>id</code> The id of the peer to disconnect.</li>
</ul>
<ul>
<li>error Reports <code>Error.PEER_NOT_FOUND</code> if <code>id</code> is not recognized.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Access_Disconnect_Result'>Access_Disconnect_Result</a></code>
            </td>
        </tr></table>

### Forget {#fuchsia.bluetooth.sys/Access.Forget}

<p>Removes all bonding information and disconnects any existing links with the peer with the
given <code>id</code>.</p>
<ul>
<li>request <code>id</code> The id of the peer to forget.</li>
</ul>
<ul>
<li>error Reports <code>Error.PEER_NOT_FOUND</code> if <code>id</code> is not recognized.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Access_Forget_Result'>Access_Forget_Result</a></code>
            </td>
        </tr></table>

### MakeDiscoverable {#fuchsia.bluetooth.sys/Access.MakeDiscoverable}

<p>Put the system into the &quot;General Discoverable&quot; mode on the BR/EDR transport. The active
host will respond to general inquiry (by regularly entering the inquiry scan mode).</p>
<ul>
<li>request <code>token</code> <a class='link' href='#ProcedureToken'>ProcedureToken</a> that will remain valid while a
discoverable mode session is active. NOTE: The system may remain discoverable until all
<a class='link' href='#Access'>Access</a> clients drop their tokens.</li>
</ul>
<ul>
<li>error Reports Error.FAILED if inquiry mode cannot be entered.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ProcedureToken'>ProcedureToken</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Access_MakeDiscoverable_Result'>Access_MakeDiscoverable_Result</a></code>
            </td>
        </tr></table>

### Pair {#fuchsia.bluetooth.sys/Access.Pair}

<p>Initiate a pairing to the remote <code>id</code> with the given <code>options</code>.
This call completes only once the pairing procedure has completed or aborted.
Returns an error if no connected peer with <code>id</code> is found or the pairing procedure fails.
If the named peer is already paired, this returns immediately with a success value - unless
the pairing is over LE and the PairingOptions.le_security_level is more secure than the
current security level, in which case we will attempt to raise security to the requested
level.</p>
<p>Pairing will take place over whichever transport is indicated by <code>options.transport</code>. If
that transport isn't currently connected, the pairing will fail with <code>Error.PEER_NOT_FOUND</code>.
Currently, if DUAL_MODE is requested, we will attempt to pair over the LE transport.</p>
<ul>
<li>request <code>id</code> The id of the peer to initiate pairing with</li>
<li>request <code>options</code> The configuration options to use for this pairing request</li>
</ul>
<ul>
<li>error Reports <code>Error.PEER_NOT_FOUND</code> if <code>id</code> is not recognized, or the peer is not
connected on the requested transport.</li>
<li>error Reports <code>Error.INVALID_ARGUMENTS</code> if ill-formed options are passed</li>
<li>error Reports <code>Error.FAILED</code> if an error occurs during pairing</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#PairingOptions'>PairingOptions</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Access_Pair_Result'>Access_Pair_Result</a></code>
            </td>
        </tr></table>

### SetDeviceClass {#fuchsia.bluetooth.sys/Access.SetDeviceClass}

<p>Set the local device class that will be visible to nearby peers when the system is in
discoverable mode.</p>
<ul>
<li>request <code>device_class</code> The device class to assign to the system.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_class</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceClass'>DeviceClass</a></code>
            </td>
        </tr></table>



### SetLocalName {#fuchsia.bluetooth.sys/Access.SetLocalName}

<p>Assign a local name for the Bluetooth system. This name will be visible to nearby peers
when the system is in discoverable mode and during name discovery procedures.</p>
<ul>
<li>request <code>name</code> The complete local name to assign to the system.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceName'>DeviceName</a></code>
            </td>
        </tr></table>



### SetPairingDelegate {#fuchsia.bluetooth.sys/Access.SetPairingDelegate}

<p>Assign a PairingDelegate to respond to drive pairing procedures. The delegate will be
configured to use the provided I/O capabilities to determine the pairing method.</p>
<p>Only one PairingDelegate can be registered at a time. Closing a PairingDelegate aborts all
on-going pairing procedures associated with a delegate and closes the PairingDelegate
previously assigned for this Access instance.</p>
<ul>
<li>request <code>input</code> Bluetooth input capability</li>
<li>request <code>output</code> Bluetooth output capability</li>
<li>request <code>delegate</code> The client end of a PairingDelegate channel.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#InputCapability'>InputCapability</a></code>
            </td>
        </tr><tr>
            <td><code>output</code></td>
            <td>
                <code><a class='link' href='#OutputCapability'>OutputCapability</a></code>
            </td>
        </tr><tr>
            <td><code>delegate</code></td>
            <td>
                <code><a class='link' href='#PairingDelegate'>PairingDelegate</a></code>
            </td>
        </tr></table>



### StartDiscovery {#fuchsia.bluetooth.sys/Access.StartDiscovery}

<p>Start a general discovery procedure. All general discoverable BR/EDR, LE,
and BR/EDR/LE devices will appear in the peer list, which can be observed by calling
<a class='link' href='#Access.WatchPeers'>Access.WatchPeers</a>.</p>
<ul>
<li>request <code>token</code> <a class='link' href='#ProcedureToken'>ProcedureToken</a> that will remain valid while
discovery is in progress. NOTE: The radio will continue performing discovery until all
<a class='link' href='#Access'>Access</a> drop their tokens.</li>
</ul>
<ul>
<li>error Reports Error.FAILED if discovery on either transport cannot be initiated.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ProcedureToken'>ProcedureToken</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Access_StartDiscovery_Result'>Access_StartDiscovery_Result</a></code>
            </td>
        </tr></table>

### WatchPeers {#fuchsia.bluetooth.sys/Access.WatchPeers}

<p>Returns a list of all peers (connectable Bluetooth devices) known to the system. The first
call results in a snapshot of all known peers to be sent immediately in the <code>updated</code> return
paremeter. Subsequent calls receive a response only when one or more entries have been
added, modified, or removed from the entries reported since the most recent call.</p>
<ul>
<li>response <code>updated</code> Peers that were added or updated since the last call to WatchPeers().</li>
<li>response <code>removed</code> Ids of peers that were removed since the last call to WatchPeers().</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>updated</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Peer'>Peer</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>removed</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a>&gt;</code>
            </td>
        </tr></table>

## Bootstrap {#Bootstrap}
*Defined in [fuchsia.bluetooth.sys/bootstrap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/bootstrap.fidl;l=23)*

<p>Protocol used to initialize persistent core Bluetooth data. This protocol populates data that
determine the identity of this device as perceived by other Bluetooth devices.</p>
<p>This protocol can be obtained only before the core Bluetooth host subsystem has generated its
own identity. Once initial data is committed, this capability becomes unavailable and remains
unavailable even if new Bluetooth adapters are attached.</p>
<p>Due to the privacy and bonding secrets involved, as well as the capability to make this device
assume the Bluetooth identity of another device, this protocol should only be exposed to
privileged components that can vouchsafe the origin of the data.</p>

### AddIdentities {#fuchsia.bluetooth.sys/Bootstrap.AddIdentities}

<p>Adds identities to be added to the unpopulated Bluetooth stack.</p>
<p>Repeated calls will append identities.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>identities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Identity'>Identity</a>&gt;</code>
            </td>
        </tr></table>



### Commit {#fuchsia.bluetooth.sys/Bootstrap.Commit}

<p>Writes all added bootstrapping data to the Bluetooth core stack. The server will close the
channel regardless of success. Returns without error if successful and the stack will be
considered initialized even if no bootstrapping data was written. Returns
INVALID_HOST_IDENTITY if any host or bonded peer data is insufficient or inconsistent, with
no effect (the client may retry by obtaining another protocol handle).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Bootstrap_Commit_Result'>Bootstrap_Commit_Result</a></code>
            </td>
        </tr></table>

## Configuration {#Configuration}
*Defined in [fuchsia.bluetooth.sys/configuration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/configuration.fidl;l=43)*

<p>Protocol to configure parameters and features for the core Bluetooth system. These settings
apply to all bt-host drivers known to the system.</p>
<p>This protocol should only be exposed to highly privileged components (e.g. Bluetooth developer
tools in a testing/qualification environment).</p>

### Update {#fuchsia.bluetooth.sys/Configuration.Update}

<p>Applies the fields present in <code>settings</code> to all bt-host drivers known to the system. Any
fields not present in <code>settings</code> will remain unchanged.</p>
<ul>
<li>request <code>settings</code> The new settings for active bt-host drivers - only modified settings
need be present.</li>
</ul>
<ul>
<li>response <code>result</code> A fully-populated table with the resultant settings after the new
settings are applied.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#Settings'>Settings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Settings'>Settings</a></code>
            </td>
        </tr></table>

## HostWatcher {#HostWatcher}
*Defined in [fuchsia.bluetooth.sys/host_watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/host_watcher.fidl;l=45)*

<p>Protocol used to observe and manage the Bluetooth controllers on the system.</p>

### SetActive {#fuchsia.bluetooth.sys/HostWatcher.SetActive}

<p>Designates the host with the given <code>id</code> as active. All Bluetooth procedures will be routed
over this host. Any previously assigned active host will be disabled and all of its pending
procedures will be terminated.</p>
<ul>
<li>error This can fail if a host with <code>id</code> was not found.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#HostId'>HostId</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#HostWatcher_SetActive_Result'>HostWatcher_SetActive_Result</a></code>
            </td>
        </tr></table>

### Watch {#fuchsia.bluetooth.sys/HostWatcher.Watch}

<p>Obtain a list of all available Bluetooth controllers and their state. A response is sent
only if this list has changed since the last time the client has sent this message.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hosts</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HostInfo'>HostInfo</a>&gt;</code>
            </td>
        </tr></table>

## PairingDelegate {#PairingDelegate}
*Defined in [fuchsia.bluetooth.sys/pairing_delegate.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/pairing_delegate.fidl;l=55)*


### OnLocalKeypress {#fuchsia.bluetooth.sys/PairingDelegate.OnLocalKeypress}

<p>The delegate can send this event to notify the peer of local keypresses
during pairing using <code>PairingMethod.PASSKEY_ENTRY</code>.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr><tr>
            <td><code>keypress</code></td>
            <td>
                <code><a class='link' href='#PairingKeypress'>PairingKeypress</a></code>
            </td>
        </tr></table>

### OnPairingComplete {#fuchsia.bluetooth.sys/PairingDelegate.OnPairingComplete}

<p>Called if the pairing procedure for the device with the given ID is completed.
This can be due to successful completion or an error (e.g. due to cancellation
by the peer, a timeout, or disconnection) which is indicated by <code>success</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr><tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### OnPairingRequest {#fuchsia.bluetooth.sys/PairingDelegate.OnPairingRequest}

<p>Called to initiate a pairing request. The delegate must respond with &quot;true&quot; or &quot;false&quot; to
either accept or reject the pairing request. If the pairing method requires a passkey
this is returned as well.</p>
<p>Any response from this method will be ignored if the OnPairingComplete
event has already been sent for <code>peer</code>.</p>
<p>The <code>displayed_passkey</code> parameter should be displayed to the user if <code>method</code> equals
<code>PairingMethod.PASSKEY_DISPLAY</code> or <code>PairingMethod.PASSKEY_COMPARISON</code>. Otherwise, this parameter
has no meaning and should be ignored.</p>
<p>The <code>entered_passkey</code> parameter only has meaning if <code>method</code> equals
<code>PairingMethod.PASSKEY_ENTRY</code>. It will be ignored otherwise.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer</code></td>
            <td>
                <code><a class='link' href='#Peer'>Peer</a></code>
            </td>
        </tr><tr>
            <td><code>method</code></td>
            <td>
                <code><a class='link' href='#PairingMethod'>PairingMethod</a></code>
            </td>
        </tr><tr>
            <td><code>displayed_passkey</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>accept</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>entered_passkey</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnRemoteKeypress {#fuchsia.bluetooth.sys/PairingDelegate.OnRemoteKeypress}

<p>Called to notify keypresses from the peer device during pairing using
<code>PairingMethod.PASSKEY_DISPLAY</code>.</p>
<p>This event is used to provide key press events to the delegate for a responsive user
experience as the user types the passkey on the peer device. This event will be called
once for each key-press.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr><tr>
            <td><code>keypress</code></td>
            <td>
                <code><a class='link' href='#PairingKeypress'>PairingKeypress</a></code>
            </td>
        </tr></table>



## ProcedureToken {#ProcedureToken}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=37)*

<p>Represents an active procedure. The validity of a handle that supports this protocol is tied to
the activity of the procedure that it is attached to. To elaborate:</p>
<ol>
<li>Closing a token handle ends the procedure that it is attached to.</li>
<li>The system closes a token handle to communicate that a procedure was internally terminated.</li>
</ol>



## **STRUCTS**

### Access_Connect_Response {#Access_Connect_Response}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=112)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Access_Disconnect_Response {#Access_Disconnect_Response}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=120)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Access_Forget_Response {#Access_Forget_Response}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=147)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Access_MakeDiscoverable_Response {#Access_MakeDiscoverable_Response}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=81)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Access_Pair_Response {#Access_Pair_Response}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=140)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Access_StartDiscovery_Response {#Access_StartDiscovery_Response}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=91)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Bootstrap_Commit_Response {#Bootstrap_Commit_Response}
*Defined in [fuchsia.bluetooth.sys/bootstrap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/bootstrap.fidl;l=36)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### HostWatcher_SetActive_Response {#HostWatcher_SetActive_Response}
*Defined in [fuchsia.bluetooth.sys/host_watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/host_watcher.fidl;l=55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Key {#Key}
*Defined in [fuchsia.bluetooth.sys/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=16)*

<p>Represents a 128-bit secret key.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Key.value">
            <td><code>value</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### LeConnectionParameters {#LeConnectionParameters}
*Defined in [fuchsia.bluetooth.sys/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=41)*

<p>The preferred LE connection parameters of the peer.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LeConnectionParameters.connection_interval">
            <td><code>connection_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LeConnectionParameters.connection_latency">
            <td><code>connection_latency</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LeConnectionParameters.supervision_timeout">
            <td><code>supervision_timeout</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Ltk {#Ltk}
*Defined in [fuchsia.bluetooth.sys/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=34)*

<p>Represents a LE Long-Term peer key used for link encyrption. The <code>ediv</code> and <code>rand</code>
fields are zero if distributed using LE Secure Connections pairing.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ltk.key">
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#PeerKey'>PeerKey</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Ltk.ediv">
            <td><code>ediv</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Ltk.rand">
            <td><code>rand</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PeerKey {#PeerKey}
*Defined in [fuchsia.bluetooth.sys/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=21)*

<p>Represents a key that was received from a peer.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PeerKey.security">
            <td><code>security</code></td>
            <td>
                <code><a class='link' href='#SecurityProperties'>SecurityProperties</a></code>
            </td>
            <td><p>The security properties of this link under which this key was received.</p>
</td>
            <td>No default</td>
        </tr><tr id="PeerKey.data">
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Key'>Key</a></code>
            </td>
            <td><p>The contents of the key.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SecurityProperties {#SecurityProperties}
*Defined in [fuchsia.bluetooth.sys/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SecurityProperties.authenticated">
            <td><code>authenticated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SecurityProperties.secure_connections">
            <td><code>secure_connections</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SecurityProperties.encryption_key_size">
            <td><code>encryption_key_size</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BondableMode {#BondableMode}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.sys/pairing_options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/pairing_options.fidl;l=20)*

<p>Whether or not the device should form a bluetooth bond during the pairing prodecure.
As described in Core Spec v5.2 | Vol 3, Part C, Sec 4.3</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BondableMode.BONDABLE">
            <td><code>BONDABLE</code></td>
            <td><code>1</code></td>
            <td><p>The device will form a bond during pairing with peers</p>
</td>
        </tr><tr id="BondableMode.NON_BONDABLE">
            <td><code>NON_BONDABLE</code></td>
            <td><code>2</code></td>
            <td><p>The device will not form a bond during pairing with peers</p>
</td>
        </tr></table>

### BootstrapError {#BootstrapError}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.sys/bootstrap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/bootstrap.fidl;l=7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BootstrapError.INVALID_HOST_IDENTITY">
            <td><code>INVALID_HOST_IDENTITY</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="BootstrapError.WRITE_FAILURE">
            <td><code>WRITE_FAILURE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### Error {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.FAILED">
            <td><code>FAILED</code></td>
            <td><code>1</code></td>
            <td><p>Operation could not be performed.</p>
</td>
        </tr><tr id="Error.PEER_NOT_FOUND">
            <td><code>PEER_NOT_FOUND</code></td>
            <td><code>2</code></td>
            <td><p>The peer designated for the operation was not found.</p>
</td>
        </tr><tr id="Error.TIMED_OUT">
            <td><code>TIMED_OUT</code></td>
            <td><code>3</code></td>
            <td><p>The time limit for the operation has expired.</p>
</td>
        </tr><tr id="Error.CANCELED">
            <td><code>CANCELED</code></td>
            <td><code>4</code></td>
            <td><p>The operation was canceled.</p>
</td>
        </tr><tr id="Error.IN_PROGRESS">
            <td><code>IN_PROGRESS</code></td>
            <td><code>5</code></td>
            <td><p>Operation already in progress.</p>
</td>
        </tr><tr id="Error.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>6</code></td>
            <td><p>Operation not supported.</p>
</td>
        </tr><tr id="Error.INVALID_ARGUMENTS">
            <td><code>INVALID_ARGUMENTS</code></td>
            <td><code>7</code></td>
            <td><p>The operation was given an invalid set of arguments.</p>
</td>
        </tr></table>

### InputCapability {#InputCapability}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.sys/pairing_delegate.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/pairing_delegate.fidl;l=11)*

<p>Input and Output Capabilities for pairing exchanges.
See Volume 3, Part C, Table 5.3 and 5.4</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InputCapability.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="InputCapability.CONFIRMATION">
            <td><code>CONFIRMATION</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="InputCapability.KEYBOARD">
            <td><code>KEYBOARD</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### LeSecurityMode {#LeSecurityMode}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.sys/security_mode.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/security_mode.fidl;l=11)*

<p>The LE Security Mode of a BLE device determines the possible security properties of the device.
The security mode does not make specific guarantees about the current security properties of a
device's connections; it sets restrictions on the allowable security properties. See Core Spec
v5.2 Vol. 3, Part C 10.2 for more details.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LeSecurityMode.MODE_1">
            <td><code>MODE_1</code></td>
            <td><code>1</code></td>
            <td><p>In LE Security Mode 1, communication is secured by encryption, and BLE-based services may
specify varying requirements for authentication, key size, or Secure Connections protection
on the encryption keys.</p>
</td>
        </tr><tr id="LeSecurityMode.SECURE_CONNECTIONS_ONLY">
            <td><code>SECURE_CONNECTIONS_ONLY</code></td>
            <td><code>2</code></td>
            <td><p>In Secure Connections Only mode, all secure communication must use 128 bit, authenticated,
and LE Secure Connections-generated encryption keys. If these encryption key properties
cannot be satisfied by a device due to system constraints, any connection involving such
a device will not be able to secure the link at all. This mode does not prevent unencrypted
communication; it merely enforces stricter policies on all encrypted communication.</p>
</td>
        </tr></table>

### OutputCapability {#OutputCapability}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.sys/pairing_delegate.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/pairing_delegate.fidl;l=17)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="OutputCapability.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="OutputCapability.DISPLAY">
            <td><code>DISPLAY</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### PairingKeypress {#PairingKeypress}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.sys/pairing_delegate.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/pairing_delegate.fidl;l=41)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PairingKeypress.DIGIT_ENTERED">
            <td><code>DIGIT_ENTERED</code></td>
            <td><code>1</code></td>
            <td><p>The user has entered a single digit.</p>
</td>
        </tr><tr id="PairingKeypress.DIGIT_ERASED">
            <td><code>DIGIT_ERASED</code></td>
            <td><code>2</code></td>
            <td><p>The user has erased a single digit.</p>
</td>
        </tr><tr id="PairingKeypress.PASSKEY_CLEARED">
            <td><code>PASSKEY_CLEARED</code></td>
            <td><code>3</code></td>
            <td><p>The user has cleared the entire passkey.</p>
</td>
        </tr><tr id="PairingKeypress.PASSKEY_ENTERED">
            <td><code>PASSKEY_ENTERED</code></td>
            <td><code>4</code></td>
            <td><p>The user has finished entering the passkey.</p>
</td>
        </tr></table>

### PairingMethod {#PairingMethod}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.sys/pairing_delegate.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/pairing_delegate.fidl;l=24)*

<p>Different types required by the Security Manager for pairing methods.
Bluetooth SIG has different requirements for different device capabilities.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PairingMethod.CONSENT">
            <td><code>CONSENT</code></td>
            <td><code>1</code></td>
            <td><p>The user is asked to accept or reject pairing.</p>
</td>
        </tr><tr id="PairingMethod.PASSKEY_DISPLAY">
            <td><code>PASSKEY_DISPLAY</code></td>
            <td><code>2</code></td>
            <td><p>The user is shown a 6-digit numerical passkey which they must enter on the
peer device.</p>
</td>
        </tr><tr id="PairingMethod.PASSKEY_COMPARISON">
            <td><code>PASSKEY_COMPARISON</code></td>
            <td><code>3</code></td>
            <td><p>The user is shown a 6-digit numerical passkey which will also shown on the
peer device. The user must compare the passkeys and accept the pairing if
the passkeys match.</p>
</td>
        </tr><tr id="PairingMethod.PASSKEY_ENTRY">
            <td><code>PASSKEY_ENTRY</code></td>
            <td><code>4</code></td>
            <td><p>The user is asked to enter a 6-digit passkey.</p>
</td>
        </tr></table>

### PairingSecurityLevel {#PairingSecurityLevel}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.sys/pairing_options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/pairing_options.fidl;l=9)*

<p>The security level required for this pairing - corresponds to the security
levels defined in the Security Manager Protocol in Vol 3, Part H, Section 2.3.1</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PairingSecurityLevel.ENCRYPTED">
            <td><code>ENCRYPTED</code></td>
            <td><code>1</code></td>
            <td><p>Encrypted without MITM protection (unauthenticated)</p>
</td>
        </tr><tr id="PairingSecurityLevel.AUTHENTICATED">
            <td><code>AUTHENTICATED</code></td>
            <td><code>2</code></td>
            <td><p>Encrypted with MITM protection (authenticated), although this level of security does not
fully protect against passive eavesdroppers</p>
</td>
        </tr></table>

### TechnologyType {#TechnologyType}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.sys/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/peer.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TechnologyType.LOW_ENERGY">
            <td><code>LOW_ENERGY</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="TechnologyType.CLASSIC">
            <td><code>CLASSIC</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="TechnologyType.DUAL_MODE">
            <td><code>DUAL_MODE</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### BondingData {#BondingData}


*Defined in [fuchsia.bluetooth.sys/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=157)*

<p>Represents the bonding data for a single peer.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BondingData.identifier">
            <td>1</td>
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td><p>The identifier that uniquely identifies this peer.</p>
</td>
        </tr><tr id="BondingData.local_address">
            <td>2</td>
            <td><code>local_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Address'>Address</a></code>
            </td>
            <td><p>The local Bluetooth identity address that this bond is associated with.</p>
</td>
        </tr><tr id="BondingData.name">
            <td>3</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceName'>DeviceName</a></code>
            </td>
            <td><p>The name of the peer, if known.</p>
</td>
        </tr><tr id="BondingData.le">
            <td>4</td>
            <td><code>le</code></td>
            <td>
                <code><a class='link' href='#LeData'>LeData</a></code>
            </td>
            <td><p>Bonding data that is present when this peer is paired on the LE transport.</p>
<p>This field is processed by the Bluetooth stack on inbound BondingData, but not present on
outbound BondingData, where <code>le_bond</code> is used instead. Should only be present if <code>le_bond</code>
and <code>bredr_bond</code> are absent.</p>
</td>
        </tr><tr id="BondingData.bredr">
            <td>5</td>
            <td><code>bredr</code></td>
            <td>
                <code><a class='link' href='#BredrData'>BredrData</a></code>
            </td>
            <td><p>Bonding data that is present when this peer is paired on the BR/EDR transport.</p>
<p>This field is processed by the Bluetooth stack on inbound BondingData, but not present on
outbound BondingData, where <code>bredr_bond</code> is used instead. Should only be present if
<code>le_bond</code> and <code>bredr_bond</code> are absent.</p>
</td>
        </tr><tr id="BondingData.address">
            <td>6</td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Address'>Address</a></code>
            </td>
            <td><p>The identity address of the peer.</p>
</td>
        </tr><tr id="BondingData.le_bond">
            <td>7</td>
            <td><code>le_bond</code></td>
            <td>
                <code><a class='link' href='#LeBondData'>LeBondData</a></code>
            </td>
            <td><p>Bonding data that is present when this peer is paired on the LE transport.</p>
</td>
        </tr><tr id="BondingData.bredr_bond">
            <td>8</td>
            <td><code>bredr_bond</code></td>
            <td>
                <code><a class='link' href='#BredrBondData'>BredrBondData</a></code>
            </td>
            <td><p>Bonding data that is present when this peer is paired on the BR/EDR transport.</p>
</td>
        </tr></table>

### BredrBondData {#BredrBondData}


*Defined in [fuchsia.bluetooth.sys/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=142)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BredrBondData.role_preference">
            <td>1</td>
            <td><code>role_preference</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#ConnectionRole'>ConnectionRole</a></code>
            </td>
            <td><p>The peer's preferred piconet role. This is determined by role switch procedures. Paging and
connecting from a peer does not automatically set this flag. If absent, the peer has not
expressed a preference.</p>
</td>
        </tr><tr id="BredrBondData.services">
            <td>2</td>
            <td><code>services</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a>&gt;[65535]</code>
            </td>
            <td><p>Known service UUIDs obtained from EIR data or SDP.</p>
</td>
        </tr><tr id="BredrBondData.link_key">
            <td>3</td>
            <td><code>link_key</code></td>
            <td>
                <code><a class='link' href='#PeerKey'>PeerKey</a></code>
            </td>
            <td><p>The semi-permanent BR/EDR key. Present if link was paired with Secure Simple Pairing or
stronger.</p>
</td>
        </tr></table>

### BredrData {#BredrData}


*Defined in [fuchsia.bluetooth.sys/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=96)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BredrData.address">
            <td>1</td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Address'>Address</a></code>
            </td>
            <td><p>The public device address of the peer.</p>
</td>
        </tr><tr id="BredrData.role_preference">
            <td>2</td>
            <td><code>role_preference</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#ConnectionRole'>ConnectionRole</a></code>
            </td>
            <td><p>The peer's preferred piconet role. This is determined by role switch procedures. Paging and
connecting from a peer does not automatically set this flag. If absent, the peer has not
expressed a preference.</p>
</td>
        </tr><tr id="BredrData.services">
            <td>3</td>
            <td><code>services</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a>&gt;[65535]</code>
            </td>
            <td><p>Known service UUIDs obtained from EIR data or SDP.</p>
</td>
        </tr><tr id="BredrData.link_key">
            <td>4</td>
            <td><code>link_key</code></td>
            <td>
                <code><a class='link' href='#PeerKey'>PeerKey</a></code>
            </td>
            <td><p>The semi-permanent BR/EDR key. Present if link was paired with Secure
Simple Pairing or stronger.</p>
</td>
        </tr></table>

### HostData {#HostData}


*Defined in [fuchsia.bluetooth.sys/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=194)*

<p>Represents persistent local host data.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="HostData.irk">
            <td>1</td>
            <td><code>irk</code></td>
            <td>
                <code><a class='link' href='#LocalKey'>LocalKey</a></code>
            </td>
            <td><p>The local Identity Resolving Key used by a bt-host device to generate Resolvable Private
Addresses when privacy is enabled.</p>
<p>May be absent for hosts that do not use LE privacy, or that only use Non-Resolvable Private
Addresses.</p>
<p>NOTE: This key is distributed to LE peers during pairing procedures. The client must take
care to assign an IRK that consistent with the local bt-host identity.</p>
</td>
        </tr></table>

### HostInfo {#HostInfo}


*Defined in [fuchsia.bluetooth.sys/host_watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/host_watcher.fidl;l=11)*

<p>Information about a Bluetooth controller and its associated host-subsystem state.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="HostInfo.id">
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#HostId'>HostId</a></code>
            </td>
            <td><p>Uniquely identifies a host on the current system.</p>
<p>This field is always present.</p>
</td>
        </tr><tr id="HostInfo.technology">
            <td>2</td>
            <td><code>technology</code></td>
            <td>
                <code><a class='link' href='#TechnologyType'>TechnologyType</a></code>
            </td>
            <td><p>The Bluetooth technologies that are supported by this adapter.</p>
<p>This field is always present.</p>
</td>
        </tr><tr id="HostInfo.address">
            <td>3</td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Address'>Address</a></code>
            </td>
            <td><p>The identity address.</p>
<p>This field is always present.</p>
</td>
        </tr><tr id="HostInfo.active">
            <td>4</td>
            <td><code>active</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether or not this is the active host. The system has one active host which
handles all Bluetooth procedures.</p>
</td>
        </tr><tr id="HostInfo.local_name">
            <td>5</td>
            <td><code>local_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceName'>DeviceName</a></code>
            </td>
            <td><p>The local name of this host. This is the name that is visible to other devices when this
host is in the discoverable mode.</p>
</td>
        </tr><tr id="HostInfo.discoverable">
            <td>6</td>
            <td><code>discoverable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not the local adapter is currently discoverable over BR/EDR and
LE physical channels.</p>
</td>
        </tr><tr id="HostInfo.discovering">
            <td>7</td>
            <td><code>discovering</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not device discovery is currently being performed.</p>
</td>
        </tr></table>

### Identity {#Identity}


*Defined in [fuchsia.bluetooth.sys/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=216)*

<p>Represents the persistent configuration of a single host-subsystem instance. This is used for
identity presentation (inquiry, inquiry response, and advertisement) and for bonding secrets
recall (encrypting link data to peers associated with this identity).</p>
<p>Each BR/EDR BD_ADDR and Low Energy public identity address used to bond should have its own
Identity instance containing corresponding peers.</p>
<p>Each Identity instance that supports LE privacy should have an Identity Resolving Key (IRK) that
is consistent with that distributed to its bonded peers.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Identity.host">
            <td>1</td>
            <td><code>host</code></td>
            <td>
                <code><a class='link' href='#HostData'>HostData</a></code>
            </td>
            <td></td>
        </tr><tr id="Identity.bonds">
            <td>2</td>
            <td><code>bonds</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BondingData'>BondingData</a>&gt;</code>
            </td>
            <td><p>All bonds that use a public identity address must contain the same local address.</p>
</td>
        </tr></table>

### LeBondData {#LeBondData}


*Defined in [fuchsia.bluetooth.sys/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=114)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="LeBondData.connection_parameters">
            <td>1</td>
            <td><code>connection_parameters</code></td>
            <td>
                <code><a class='link' href='#LeConnectionParameters'>LeConnectionParameters</a></code>
            </td>
            <td><p>The peer's preferred connection parameters, if known.</p>
</td>
        </tr><tr id="LeBondData.services">
            <td>2</td>
            <td><code>services</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a>&gt;[65535]</code>
            </td>
            <td><p>Known GATT service UUIDs.</p>
</td>
        </tr><tr id="LeBondData.irk">
            <td>3</td>
            <td><code>irk</code></td>
            <td>
                <code><a class='link' href='#PeerKey'>PeerKey</a></code>
            </td>
            <td><p>Identity Resolving RemoteKey used to generate and resolve random addresses.</p>
</td>
        </tr><tr id="LeBondData.csrk">
            <td>4</td>
            <td><code>csrk</code></td>
            <td>
                <code><a class='link' href='#PeerKey'>PeerKey</a></code>
            </td>
            <td><p>Connection Signature Resolving RemoteKey used for data signing without encryption.</p>
</td>
        </tr><tr id="LeBondData.peer_ltk">
            <td>5</td>
            <td><code>peer_ltk</code></td>
            <td>
                <code><a class='link' href='#Ltk'>Ltk</a></code>
            </td>
            <td><p>LE long-term key used to encrypt a connection when the peer is in the LE Peripheral role.</p>
<p>In legacy pairing (<code>peer_ltk.security.secure_connections</code> is false),  this key corresponds
to the key distributed by the peer. In Secure Connections pairing there is only one LTK and
<code>peer_ltk</code> is the same as <code>local_ltk</code>.</p>
</td>
        </tr><tr id="LeBondData.local_ltk">
            <td>6</td>
            <td><code>local_ltk</code></td>
            <td>
                <code><a class='link' href='#Ltk'>Ltk</a></code>
            </td>
            <td><p>LE long-term key used to encrypt a connection when the peer is in the LE Central role.</p>
<p>In legacy pairing (<code>local_ltk.security.secure_connections</code> is false), this key corresponds
to the key distributed by the local device. In Secure Connections pairing there is only one
LTK and <code>local_ltk</code> is the same as <code>peer_ltk</code>.</p>
</td>
        </tr></table>

### LeData {#LeData}


*Defined in [fuchsia.bluetooth.sys/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=48)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="LeData.address">
            <td>1</td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Address'>Address</a></code>
            </td>
            <td><p>The identity address of the peer.</p>
</td>
        </tr><tr id="LeData.connection_parameters">
            <td>2</td>
            <td><code>connection_parameters</code></td>
            <td>
                <code><a class='link' href='#LeConnectionParameters'>LeConnectionParameters</a></code>
            </td>
            <td><p>The peer's preferred connection parameters, if known.</p>
</td>
        </tr><tr id="LeData.services">
            <td>3</td>
            <td><code>services</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a>&gt;[65535]</code>
            </td>
            <td><p>Known GATT service UUIDs.</p>
</td>
        </tr><tr id="LeData.ltk">
            <td>4</td>
            <td><code>ltk</code></td>
            <td>
                <code><a class='link' href='#Ltk'>Ltk</a></code>
            </td>
            <td><p>The LE long-term key. Present if the link was encrypted. This field is superseded by the
<code>peer_ltk</code> and <code>local_ltk</code> fields. It is invalid for the <code>ltk</code> field to be present
simultaneously with the <code>peer_ltk</code> and <code>local_ltk</code> fields. In particular:</p>
<ul>
<li>LeData generated and notified by the Bluetooth system no longer populates this field.</li>
<li>LeData supplied by a client of the Bluetooth system (e.g.
<a class='link' href='#Bootstrap'>Bootstrap</a>) can continue to use this field but is encouraged to
migrate to the new fields.</li>
</ul>
</td>
        </tr><tr id="LeData.irk">
            <td>5</td>
            <td><code>irk</code></td>
            <td>
                <code><a class='link' href='#PeerKey'>PeerKey</a></code>
            </td>
            <td><p>Identity Resolving RemoteKey used to generate and resolve random addresses.</p>
</td>
        </tr><tr id="LeData.csrk">
            <td>6</td>
            <td><code>csrk</code></td>
            <td>
                <code><a class='link' href='#PeerKey'>PeerKey</a></code>
            </td>
            <td><p>Connection Signature Resolving RemoteKey used for data signing without encryption.</p>
</td>
        </tr><tr id="LeData.peer_ltk">
            <td>7</td>
            <td><code>peer_ltk</code></td>
            <td>
                <code><a class='link' href='#Ltk'>Ltk</a></code>
            </td>
            <td><p>LE long-term key used to encrypt a connection when the peer is in the LE
Peripheral role.</p>
<p>In legacy pairing (<code>peer_ltk.security.secure_connections</code> is false),
this key corresponds to the key distributed by the peer. In Secure
Connections pairing there is only one LTK and <code>peer_ltk</code> is the same as
<code>local_ltk</code>.</p>
</td>
        </tr><tr id="LeData.local_ltk">
            <td>8</td>
            <td><code>local_ltk</code></td>
            <td>
                <code><a class='link' href='#Ltk'>Ltk</a></code>
            </td>
            <td><p>LE long-term key used to encrypt a connection when the peer is in the LE
Central role.</p>
<p>In legacy pairing (<code>local_ltk.security.secure_connections</code> is false),
this key corresponds to the key distributed by the local device. In Secure
Connections pairing there is only one LTK and <code>local_ltk</code> is the same as
<code>peer_ltk</code>.</p>
</td>
        </tr></table>

### PairingOptions {#PairingOptions}


*Defined in [fuchsia.bluetooth.sys/pairing_options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/pairing_options.fidl;l=29)*

<p>Parameters that give a caller more fine-grained control over the pairing process. All of the
fields of this table are optional and pairing can still succeed if none of them are set.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="PairingOptions.le_security_level">
            <td>1</td>
            <td><code>le_security_level</code></td>
            <td>
                <code><a class='link' href='#PairingSecurityLevel'>PairingSecurityLevel</a></code>
            </td>
            <td><p>Only relevant for LE. If present, determines the Security Manager security level to pair
with. If not present, defaults to PairingSecurityLevel.AUTHENTICATED.</p>
</td>
        </tr><tr id="PairingOptions.bondable_mode">
            <td>2</td>
            <td><code>bondable_mode</code></td>
            <td>
                <code><a class='link' href='#BondableMode'>BondableMode</a></code>
            </td>
            <td><p>If transport is LOW_ENERGY or DUAL_MODE, whether the device should form a bond or not during
pairing. If not present, the pairing will default to bondable mode.</p>
<p>If transport is CLASSIC, this option must be absent or otherwise the value BONDABLE.
NON_BONDABLE mode is not currently supported for the CLASSIC transport</p>
</td>
        </tr><tr id="PairingOptions.transport">
            <td>3</td>
            <td><code>transport</code></td>
            <td>
                <code><a class='link' href='#TechnologyType'>TechnologyType</a></code>
            </td>
            <td><p>If transport is LOW_ENERGY, indicate a desire to pair over the LE transport.
If transport is CLASSIC, indicate a desire to pair over the Br/Edr transport.
If transport is DUAL_MODE, indicate a desire to pair over both transports.
If absent, shall be interpreted as DUAL_MODE</p>
</td>
        </tr></table>

### Peer {#Peer}


*Defined in [fuchsia.bluetooth.sys/peer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/peer.fidl;l=20)*

<p>Represents a remote BR/EDR, LE, or dual-mode BR/EDR/LE peer.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Peer.id">
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td><p>Uniquely identifies this peer on the current system.</p>
<p>This field is always present.</p>
</td>
        </tr><tr id="Peer.address">
            <td>2</td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Address'>Address</a></code>
            </td>
            <td><p>Bluetooth device address that identifies this peer. Clients
should display this field to the user when <code>name</code> is not available.</p>
<p>This field is always present.</p>
<p>NOTE: Clients should use the <code>identifier</code> field to keep track of peers instead of their
address.</p>
</td>
        </tr><tr id="Peer.technology">
            <td>3</td>
            <td><code>technology</code></td>
            <td>
                <code><a class='link' href='#TechnologyType'>TechnologyType</a></code>
            </td>
            <td><p>The Bluetooth technologies that are supported by this peer.</p>
<p>This field is always present.</p>
</td>
        </tr><tr id="Peer.connected">
            <td>4</td>
            <td><code>connected</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not a BR/EDR and/or LE connection exists to this peer.</p>
<p>This field is always present.</p>
</td>
        </tr><tr id="Peer.bonded">
            <td>5</td>
            <td><code>bonded</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not this peer is bonded.</p>
<p>This field is always present.</p>
</td>
        </tr><tr id="Peer.name">
            <td>6</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceName'>DeviceName</a></code>
            </td>
            <td><p>The name of the peer, if known.</p>
</td>
        </tr><tr id="Peer.appearance">
            <td>7</td>
            <td><code>appearance</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Appearance'>Appearance</a></code>
            </td>
            <td><p>The LE appearance property. Present if this peer supports LE and the
appearance information was obtained over advertising and/or GATT.</p>
</td>
        </tr><tr id="Peer.device_class">
            <td>8</td>
            <td><code>device_class</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#DeviceClass'>DeviceClass</a></code>
            </td>
            <td><p>The class of device for this device, if known.</p>
</td>
        </tr><tr id="Peer.rssi">
            <td>9</td>
            <td><code>rssi</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>The most recently obtained advertising signal strength for this peer. Present if known.</p>
</td>
        </tr><tr id="Peer.tx_power">
            <td>10</td>
            <td><code>tx_power</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>The most recently obtained transmission power for this peer. Present if known.</p>
</td>
        </tr><tr id="Peer.services">
            <td>11</td>
            <td><code>services</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a>&gt;[65535]</code>
            </td>
            <td><p>The list of service UUIDs known to be available on this peer.</p>
<p>This is a legacy field that should not be depended on for new code.</p>
</td>
        </tr><tr id="Peer.le_services">
            <td>12</td>
            <td><code>le_services</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a>&gt;[65535]</code>
            </td>
            <td><p>The list of service UUIDs known to be available on the LE transport.</p>
<p>Never present if technology is CLASSIC.</p>
</td>
        </tr><tr id="Peer.bredr_services">
            <td>13</td>
            <td><code>bredr_services</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#Uuid'>Uuid</a>&gt;[65535]</code>
            </td>
            <td><p>The cached list of service UUIDs previously discovered on the BR/EDR transport.
Services are not removed if peer is disconnected if subsequent searches don't find them.</p>
<p>Never present if technology is LOW_ENERGY.</p>
<p>This is a legacy field that should not be depended on for new code.</p>
</td>
        </tr></table>

### Settings {#Settings}


*Defined in [fuchsia.bluetooth.sys/configuration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/configuration.fidl;l=9)*

<p>Represents the Bluetooth Host Subsystem parameters available for configuration. Each parameter
is set to a default upon Bluetooth system initialization. The default values for each parameter
can be found in //src/connectivity/bluetooth/core/bt-gap/config/default.js.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Settings.le_privacy">
            <td>1</td>
            <td><code>le_privacy</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true then enable the LE Privacy feature, if false disable it. If not present, leaves the
current value unchanged. When enabled, all BLE procedures that broadcast the local device
address (active scanning, connection initiation, and advertising) use a Resolvable Private
Address type. When disabled, these procedures reveal the local public identity address
assigned to the controller.</p>
<p>Enabling this feature is highly recommended on products.</p>
</td>
        </tr><tr id="Settings.le_background_scan">
            <td>2</td>
            <td><code>le_background_scan</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true then enable LE background-scan feature, if false disable it. If not present, leaves
the current value unchanged. When enabled, the system maintains an on-going passive scan
and establishes connections to bonded peers that are in &quot;Connectable&quot; or &quot;Directed
Connectable&quot; mode.</p>
</td>
        </tr><tr id="Settings.bredr_connectable_mode">
            <td>3</td>
            <td><code>bredr_connectable_mode</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true then enable BR/EDR connectable mode, if false disable it. If not present, leaves
the current value unchanged. When enabled, bt-host devices are put into BR/EDR page scan
mode and accept connections.</p>
</td>
        </tr><tr id="Settings.le_security_mode">
            <td>4</td>
            <td><code>le_security_mode</code></td>
            <td>
                <code><a class='link' href='#LeSecurityMode'>LeSecurityMode</a></code>
            </td>
            <td><p>If present then sets the LE Security mode of the Host Subsystem, if not present leaves the
current value unchanged. See BT Core Spec v5.2 Vol. 3 Part C 10.2 for more details. If
present and set to Secure Connections Only mode, any active connections not meeting the
requirements of Secure Connections Only mode are disconnected.</p>
</td>
        </tr></table>



## **UNIONS**

### Access_Connect_Result {#Access_Connect_Result}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=112)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Access_Connect_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Access_Connect_Response'>Access_Connect_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Access_Connect_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Access_Disconnect_Result {#Access_Disconnect_Result}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=120)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Access_Disconnect_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Access_Disconnect_Response'>Access_Disconnect_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Access_Disconnect_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Access_Forget_Result {#Access_Forget_Result}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=147)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Access_Forget_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Access_Forget_Response'>Access_Forget_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Access_Forget_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Access_MakeDiscoverable_Result {#Access_MakeDiscoverable_Result}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=81)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Access_MakeDiscoverable_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Access_MakeDiscoverable_Response'>Access_MakeDiscoverable_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Access_MakeDiscoverable_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Access_Pair_Result {#Access_Pair_Result}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=140)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Access_Pair_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Access_Pair_Response'>Access_Pair_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Access_Pair_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Access_StartDiscovery_Result {#Access_StartDiscovery_Result}
*Defined in [fuchsia.bluetooth.sys/access.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/access.fidl;l=91)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Access_StartDiscovery_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Access_StartDiscovery_Response'>Access_StartDiscovery_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Access_StartDiscovery_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Bootstrap_Commit_Result {#Bootstrap_Commit_Result}
*Defined in [fuchsia.bluetooth.sys/bootstrap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/bootstrap.fidl;l=36)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Bootstrap_Commit_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Bootstrap_Commit_Response'>Bootstrap_Commit_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Bootstrap_Commit_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#BootstrapError'>BootstrapError</a></code>
            </td>
            <td></td>
        </tr></table>

### HostWatcher_SetActive_Result {#HostWatcher_SetActive_Result}
*Defined in [fuchsia.bluetooth.sys/host_watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/host_watcher.fidl;l=55)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="HostWatcher_SetActive_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#HostWatcher_SetActive_Response'>HostWatcher_SetActive_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="HostWatcher_SetActive_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_PEER_SERVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/peer.fidl;l=17">MAX_PEER_SERVICES</a></td>
            <td>
                    <code>65535</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Maximum number of discovered services for each transport. Currently set to the number of valid
16-bit handles or PSMs used to access services.</p>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LocalKey">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.sys/identity.fidl;l=30">LocalKey</a></td>
            <td>
                <code>fuchsia.bluetooth.sys/Key</code></td>
            <td><p>Represents a locally generated key that is distributed across one or more bonds.</p>
</td>
        </tr></table>

