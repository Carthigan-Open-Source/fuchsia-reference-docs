<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.virtualization



## **PROTOCOLS**

## BalloonController {#BalloonController}
*Defined in [fuchsia.virtualization/balloon_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/balloon_controller.fidl;l=16)*

<p>A <code>BalloonController</code> controls a guest instance's memory balloon.</p>


### GetMemStats {#BalloonController.GetMemStats}

<p>Get memory statistics of the guest instance.</p>


#### Request {#BalloonController.GetMemStats_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BalloonController.GetMemStats_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>mem_stats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MemStat'>MemStat</a>&gt;?</code>
            </td>
        </tr></table>

### GetNumPages {#BalloonController.GetNumPages}

<p>Get the number of pages in the memory balloon.</p>


#### Request {#BalloonController.GetNumPages_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BalloonController.GetNumPages_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>num_pages</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### RequestNumPages {#BalloonController.RequestNumPages}

<p>Request a number of pages to be supplied to the memory balloon.</p>
<p>If <code>num_pages</code> is greater than the current value, the guest instance will
provide additional pages to the memory balloon. If <code>num_pages</code> is less
than the current value, the guest instance is free to reclaim pages from
the memory balloon.</p>


#### Request {#BalloonController.RequestNumPages_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>num_pages</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



## Guest {#Guest}
*Defined in [fuchsia.virtualization/guest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest.fidl;l=10)*

<p>A <code>Guest</code> provides access to services of a guest instance.</p>


### GetConsole {#Guest.GetConsole}

<p>Get a guest console.</p>
<p>The details regarding what output is produced and what input is accepted
are determined by each guest, but will typically be a read/write socket
with a shell.</p>
<p>Returns ZX_ERR_UNAVAILABLE if the guest has no configured console.</p>


#### Request {#Guest.GetConsole_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Guest.GetConsole_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Guest_GetConsole_Result'>Guest_GetConsole_Result</a></code>
            </td>
        </tr></table>

### GetSerial {#Guest.GetSerial}

<p>Get the socket for low-level guest debug logs.</p>
<p>The details regarding what output is produced and what input is accepted
are determined by each guest, but will typically be a read-only socket
with the guest kernel's serial logs.</p>


#### Request {#Guest.GetSerial_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Guest.GetSerial_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>

## GuestConfigProvider {#GuestConfigProvider}
*Defined in [fuchsia.virtualization/guest_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=168)*

<p>Protocol to provide a guest's configuration.</p>


### Get {#GuestConfigProvider.Get}

<p>Get the |guest_config|.</p>


#### Request {#GuestConfigProvider.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#GuestConfigProvider.Get_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>guest_config</code></td>
            <td>
                <code><a class='link' href='#GuestConfig'>GuestConfig</a></code>
            </td>
        </tr></table>

## GuestVsockAcceptor {#GuestVsockAcceptor}
*Defined in [fuchsia.virtualization/vsock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/vsock.fidl;l=19)*

<p>Exposed by guests capable of listening via vsocks. On a request to establish
a connection, the <code>Accept</code> method will be called. If the port is open and
accepting connections, the implementation should return <code>ZX_OK</code>.</p>
<p>Also see <code>GuestVsockEndpoint</code>.</p>


### Accept {#GuestVsockAcceptor.Accept}



#### Request {#GuestVsockAcceptor.Accept_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>src_cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>src_port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
        </tr></table>


#### Response {#GuestVsockAcceptor.Accept_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## GuestVsockEndpoint {#GuestVsockEndpoint}
*Defined in [fuchsia.virtualization/vsock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/vsock.fidl;l=68)*

<p>Exposed by guests capable of handling vsock traffic. During
initialization the Manager will assign a unique CID to this endpoint and
provide a <code>HostVsockConnector</code> that can be used to establish outbound
connections. The implementation should provide a <code>GuestVsockAcceptor</code>
implementation that can handle any inbound connection requests.</p>


### OnShutdown {#GuestVsockEndpoint.OnShutdown}





#### Response {#GuestVsockEndpoint.OnShutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>src_cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>src_port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>dst_cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>dst_port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### SetContextId {#GuestVsockEndpoint.SetContextId}



#### Request {#GuestVsockEndpoint.SetContextId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>connector</code></td>
            <td>
                <code><a class='link' href='#HostVsockConnector'>HostVsockConnector</a></code>
            </td>
        </tr><tr>
            <td><code>acceptor</code></td>
            <td>
                <code>request&lt;<a class='link' href='#GuestVsockAcceptor'>GuestVsockAcceptor</a>&gt;</code>
            </td>
        </tr></table>



## HostVsockAcceptor {#HostVsockAcceptor}
*Defined in [fuchsia.virtualization/vsock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/vsock.fidl;l=34)*

<p>Exposed by a host capable of listening via vsocks. A variant of a
<code>GuestVsockAcceptor</code> that is responsible for creating the <code>handle</code> with which
to communicate. The <code>handle</code> will be either a socket or a channel, depending
on the current configuration.</p>


### Accept {#HostVsockAcceptor.Accept}



#### Request {#HostVsockAcceptor.Accept_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>src_cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>src_port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HostVsockAcceptor.Accept_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
        </tr></table>

## HostVsockConnector {#HostVsockConnector}
*Defined in [fuchsia.virtualization/vsock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/vsock.fidl;l=50)*

<p>Exposed by a host capable of connecting via vsocks. This allows a guest to
identify itself via {src_cid, src_port}, and request to connect to
{cid, port}. The host should return <code>ZX_OK</code>, and create a handle with which
to communicate. The <code>handle</code> will be either a socket or a channel, depending
on the current configuration.</p>


### Connect {#HostVsockConnector.Connect}



#### Request {#HostVsockConnector.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>src_cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>src_port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HostVsockConnector.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
        </tr></table>

## HostVsockEndpoint {#HostVsockEndpoint}
*Defined in [fuchsia.virtualization/vsock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/vsock.fidl;l=84)*

<p>Exposed by a host to provide the ability for listeners to be multiplexed by
port and to manage dynamic port allocation for outbound connections.</p>


### Connect {#HostVsockEndpoint.Connect}

<p>Similar to <code>HostVsockConnector.Connect</code> except the <code>src_cid</code> is
<code>HOST_CID</code> and <code>src_port</code> is generated automatically.</p>


#### Request {#HostVsockEndpoint.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
        </tr></table>


#### Response {#HostVsockEndpoint.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Listen {#HostVsockEndpoint.Listen}

<p>Register <code>acceptor</code> to be invoked for any connection requests to <code>port</code>.</p>


#### Request {#HostVsockEndpoint.Listen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>acceptor</code></td>
            <td>
                <code><a class='link' href='#HostVsockAcceptor'>HostVsockAcceptor</a></code>
            </td>
        </tr></table>


#### Response {#HostVsockEndpoint.Listen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Manager {#Manager}
*Defined in [fuchsia.virtualization/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/manager.fidl;l=28)*



### Connect {#Manager.Connect}

<p>Connect to a currently running guest environment identified by <code>id</code>. The
<code>id</code> can be found via a call to <code>List</code>.</p>
<p>This is intended for diagnostic purposes only.</p>


#### Request {#Manager.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>env</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Realm'>Realm</a>&gt;</code>
            </td>
        </tr></table>



### Create {#Manager.Create}

<p>Create a new environment in which guests can be launched.</p>
<p>The <code>label</code> is a string that is used for diagnostic purposes, such as
naming resources and dumping debug info.</p>


#### Request {#Manager.Create_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>label</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr><tr>
            <td><code>env</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Realm'>Realm</a>&gt;</code>
            </td>
        </tr></table>



### List {#Manager.List}

<p>Query for existing guest environments.</p>
<p>This is intended for diagnostic purposes only.</p>


#### Request {#Manager.List_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Manager.List_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>env_infos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EnvironmentInfo'>EnvironmentInfo</a>&gt;</code>
            </td>
        </tr></table>

## Realm {#Realm}
*Defined in [fuchsia.virtualization/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/realm.fidl;l=8)*



### ConnectToBalloon {#Realm.ConnectToBalloon}

<p>Connect to the memory balloon of a currently running guest instance
identified by <code>cid</code>.</p>


#### Request {#Realm.ConnectToBalloon_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#BalloonController'>BalloonController</a>&gt;</code>
            </td>
        </tr></table>



### ConnectToInstance {#Realm.ConnectToInstance}

<p>Connect to a currently running guest instance identified by <code>cid</code>. The
<code>cid</code> can be found via the return value of <code>LaunchInstance</code> or a call to
<code>ListInstances</code>.</p>


#### Request {#Realm.ConnectToInstance_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Guest'>Guest</a>&gt;</code>
            </td>
        </tr></table>



### GetHostVsockEndpoint {#Realm.GetHostVsockEndpoint}

<p>Returns an interface that can be used to access the host vsock endpoint.</p>


#### Request {#Realm.GetHostVsockEndpoint_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>endpoint</code></td>
            <td>
                <code>request&lt;<a class='link' href='#HostVsockEndpoint'>HostVsockEndpoint</a>&gt;</code>
            </td>
        </tr></table>



### LaunchInstance {#Realm.LaunchInstance}

<p>Launch a new guest instance into this environment. The <code>cid</code> of the
instance is returned so that it can be uniquely identified.</p>


#### Request {#Realm.LaunchInstance_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#component_url'>component_url</a></code>
            </td>
        </tr><tr>
            <td><code>label</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr><tr>
            <td><code>guest_config</code></td>
            <td>
                <code><a class='link' href='#GuestConfig'>GuestConfig</a></code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Guest'>Guest</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Realm.LaunchInstance_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### ListInstances {#Realm.ListInstances}

<p>Query for guests running in this environment.</p>


#### Request {#Realm.ListInstances_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Realm.ListInstances_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>instances</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InstanceInfo'>InstanceInfo</a>&gt;</code>
            </td>
        </tr></table>

## WaylandDispatcher {#WaylandDispatcher}
*Defined in [fuchsia.virtualization/guest_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=84)*

<p>Protocol to receive channels for Wayland connections.</p>


### OnNewConnection {#WaylandDispatcher.OnNewConnection}

<p>Inform dispatcher of new connection.</p>
<p>When a client opens a new connection to the virtio_wl device, a new
zx::channel will be created for that connection. The virtio_wl device
will retain one endpoint of that channel and the other endpoint will be
provided to this method. The messages on the channel will be Wayland
protocol messages as sent by the client. Each channel datagram will
contain 1 or more complete Wayland messages.</p>


#### Request {#WaylandDispatcher.OnNewConnection_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### BlockSpec [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BlockSpec data-text="BlockSpec"}
*Defined in [fuchsia.virtualization/guest_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=63)*

<p>Properties describing a block device.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockSpec.id">
            <td><code>id</code></td>
            <td>
                <code>string[20]</code>
            </td>
            <td><p>A label used to identify the block device.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockSpec.mode">
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#BlockMode'>BlockMode</a></code>
            </td>
            <td><p>The access mode for the block backing file.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockSpec.format">
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#BlockFormat'>BlockFormat</a></code>
            </td>
            <td><p>The data format of the backing file.</p>

</td>
            <td>No default</td>
        </tr><tr id="BlockSpec.file">
            <td><code>file</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File'>File</a></code>
            </td>
            <td><p>The underlying file that stores the drive contents.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### EnvironmentInfo  {#EnvironmentInfo data-text="EnvironmentInfo"}
*Defined in [fuchsia.virtualization/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/manager.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EnvironmentInfo.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>A globally unique identifier for this environment.</p>

</td>
            <td>No default</td>
        </tr><tr id="EnvironmentInfo.label">
            <td><code>label</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The string provided to <code>Manager.Create</code>.</p>

</td>
            <td>No default</td>
        </tr><tr id="EnvironmentInfo.instances">
            <td><code>instances</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InstanceInfo'>InstanceInfo</a>&gt;</code>
            </td>
            <td><p>List of guests running in this environment.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Guest_GetConsole_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Guest_GetConsole_Response data-text="Guest_GetConsole_Response"}
*Defined in [fuchsia.virtualization/guest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest.fidl;l=18)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Guest_GetConsole_Response.socket">
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### InstanceInfo  {#InstanceInfo data-text="InstanceInfo"}
*Defined in [fuchsia.virtualization/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/manager.fidl;l=17)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InstanceInfo.cid">
            <td><code>cid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Context ID to use to address this guest for vsocket communications. This
can also be used to uniquely identify a guest within an environment.</p>

</td>
            <td>No default</td>
        </tr><tr id="InstanceInfo.label">
            <td><code>label</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The <code>label</code> string originally provided in the <code>LaunchInfo</code> structure
or, if it was the null, the <code>url</code></p>

</td>
            <td>No default</td>
        </tr>
</table>

### MagmaDevice  {#MagmaDevice data-text="MagmaDevice"}
*Defined in [fuchsia.virtualization/guest_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=111)*

<p>Properties describing a virtio_magma device.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MagmaDevice.memory">
            <td><code>memory</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The amount of guest-physical address space to allocate for virtio_magma
buffers.</p>
<p>Default to a 16GiB allocation.</p>

</td>
            <td>17179869184</td>
        </tr>
</table>

### MemStat  {#MemStat data-text="MemStat"}
*Defined in [fuchsia.virtualization/balloon_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/balloon_controller.fidl;l=9)*

<p>Contains a memory statistic for the balloon device.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MemStat.tag">
            <td><code>tag</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MemStat.val">
            <td><code>val</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MemorySpec  {#MemorySpec data-text="MemorySpec"}
*Defined in [fuchsia.virtualization/guest_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=35)*

<p>Properties describing a region of guest physical address space.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MemorySpec.base">
            <td><code>base</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
            <td><p>Base address of a region of guest physical address space.</p>

</td>
            <td>No default</td>
        </tr><tr id="MemorySpec.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of a region of guest physical address space.</p>

</td>
            <td>No default</td>
        </tr><tr id="MemorySpec.policy">
            <td><code>policy</code></td>
            <td>
                <code><a class='link' href='#MemoryPolicy'>MemoryPolicy</a></code>
            </td>
            <td><p>Memory policy of a region of guest physical address space.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### NetSpec  {#NetSpec data-text="NetSpec"}
*Defined in [fuchsia.virtualization/guest_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=75)*

<p>Properites describing a network device.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NetSpec.mac_address">
            <td><code>mac_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>MAC address for the network device.</p>

</td>
            <td>No default</td>
        </tr><tr id="NetSpec.enable_bridge">
            <td><code>enable_bridge</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether to bridge the network device with the host network device.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WaylandDevice [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WaylandDevice data-text="WaylandDevice"}
*Defined in [fuchsia.virtualization/guest_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=99)*

<p>Properties describing a virtio_wl device.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WaylandDevice.memory">
            <td><code>memory</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The amount of guest-physical address space to allocate for virtio_wl
buffers.</p>
<p>Default to a 1GiB allocation.</p>

</td>
            <td>1073741824</td>
        </tr><tr id="WaylandDevice.dispatcher">
            <td><code>dispatcher</code></td>
            <td>
                <code><a class='link' href='#WaylandDispatcher'>WaylandDispatcher</a></code>
            </td>
            <td><p>The dispatcher for new virtio_wl connections.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BlockFormat [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BlockFormat}
Type: <code>uint32</code>

*Defined in [fuchsia.virtualization/guest_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=55)*

<p>Data format of the file backing a block device.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BlockFormat.RAW">
            <td><code>RAW</code></td>
            <td><code>0</code></td>
            <td><p>Raw IO. All reads and writes go directly to disk as a flat file.</p>

</td>
        </tr><tr id="BlockFormat.QCOW">
            <td><code>QCOW</code></td>
            <td><code>1</code></td>
            <td><p>QCOW image. All reads and writes go to a QCOW image.</p>

</td>
        </tr></table>

### BlockMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BlockMode}
Type: <code>uint32</code>

*Defined in [fuchsia.virtualization/guest_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=45)*

<p>Mode of the file backing a block device.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BlockMode.READ_WRITE">
            <td><code>READ_WRITE</code></td>
            <td><code>0</code></td>
            <td><p>Reads and writes are allowed.</p>

</td>
        </tr><tr id="BlockMode.READ_ONLY">
            <td><code>READ_ONLY</code></td>
            <td><code>1</code></td>
            <td><p>Only reads are allowed.</p>

</td>
        </tr><tr id="BlockMode.VOLATILE_WRITE">
            <td><code>VOLATILE_WRITE</code></td>
            <td><code>2</code></td>
            <td><p>Writes are allowed, but are stored in memory, not to disk.</p>

</td>
        </tr></table>

### KernelType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#KernelType}
Type: <code>uint32</code>

*Defined in [fuchsia.virtualization/guest_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=17)*

<p>Type of kernel used by a guest.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="KernelType.ZIRCON">
            <td><code>ZIRCON</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="KernelType.LINUX">
            <td><code>LINUX</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### MemoryPolicy [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#MemoryPolicy}
Type: <code>uint32</code>

*Defined in [fuchsia.virtualization/guest_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=23)*

<p>Memory policy for a MemorySpec.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MemoryPolicy.GUEST_CACHED">
            <td><code>GUEST_CACHED</code></td>
            <td><code>0</code></td>
            <td><p>Map a VMO as cached memory into a guest physical address space.</p>

</td>
        </tr><tr id="MemoryPolicy.HOST_CACHED">
            <td><code>HOST_CACHED</code></td>
            <td><code>1</code></td>
            <td><p>Map a VMO with 1:1 correspondence with host memory as cached memory into
a guest physical address space.</p>

</td>
        </tr><tr id="MemoryPolicy.HOST_DEVICE">
            <td><code>HOST_DEVICE</code></td>
            <td><code>2</code></td>
            <td><p>Map a VMO with 1:1 correspondence with host memory as device memory into
a guest physical address space.</p>

</td>
        </tr></table>



## **TABLES**

### GuestConfig [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#GuestConfig data-text="GuestConfig"}


*Defined in [fuchsia.virtualization/guest_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=120)*

<p>The configuration required to start up a guest.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="GuestConfig.kernel_type">
            <td>1</td>
            <td><code>kernel_type</code></td>
            <td>
                <code><a class='link' href='#KernelType'>KernelType</a></code>
            </td>
            <td><p>Type of kernel to load. Cannot be changed from the command-line.</p>

</td>
        </tr><tr id="GuestConfig.kernel">
            <td>2</td>
            <td><code>kernel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File'>File</a></code>
            </td>
            <td><p>File to load the kernel from. Cannot be changed from the command-line.</p>

</td>
        </tr><tr id="GuestConfig.ramdisk">
            <td>3</td>
            <td><code>ramdisk</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File'>File</a></code>
            </td>
            <td><p>File to load the initial RAM disk from. Cannot be changed from the
command-line.</p>

</td>
        </tr><tr id="GuestConfig.dtb_overlay">
            <td>4</td>
            <td><code>dtb_overlay</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File'>File</a></code>
            </td>
            <td><p>File to load the dtb overlay for a Linux kernel from. Cannot be changed
from the command-line.</p>

</td>
        </tr><tr id="GuestConfig.cmdline">
            <td>5</td>
            <td><code>cmdline</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Kernel command-line to use. Cannot be changed from the command-line.</p>

</td>
        </tr><tr id="GuestConfig.cmdline_add">
            <td>6</td>
            <td><code>cmdline_add</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>Additional kernel command-lines to append to the main command-line.</p>

</td>
        </tr><tr id="GuestConfig.cpus">
            <td>7</td>
            <td><code>cpus</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The number of CPUs to provide to a guest.</p>

</td>
        </tr><tr id="GuestConfig.memory">
            <td>8</td>
            <td><code>memory</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MemorySpec'>MemorySpec</a>&gt;[32]</code>
            </td>
            <td><p>The layout of memory to be mapped into a guest.</p>

</td>
        </tr><tr id="GuestConfig.interrupts">
            <td>9</td>
            <td><code>interrupts</code></td>
            <td>
                <code>vector&lt;uint32&gt;[128]</code>
            </td>
            <td><p>A list of physical interrupts to bind to.</p>

</td>
        </tr><tr id="GuestConfig.block_devices">
            <td>10</td>
            <td><code>block_devices</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BlockSpec'>BlockSpec</a>&gt;[32]</code>
            </td>
            <td><p>A list of block devices to give a guest. Cannot be changed from the
command-line.</p>

</td>
        </tr><tr id="GuestConfig.net_devices">
            <td>11</td>
            <td><code>net_devices</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NetSpec'>NetSpec</a>&gt;[32]</code>
            </td>
            <td><p>A list of specifications for network devices.</p>

</td>
        </tr><tr id="GuestConfig.wayland_device">
            <td>12</td>
            <td><code>wayland_device</code></td>
            <td>
                <code><a class='link' href='#WaylandDevice'>WaylandDevice</a></code>
            </td>
            <td><p>Optional virtio-wl device.</p>

</td>
        </tr><tr id="GuestConfig.magma_device">
            <td>13</td>
            <td><code>magma_device</code></td>
            <td>
                <code><a class='link' href='#MagmaDevice'>MagmaDevice</a></code>
            </td>
            <td><p>Optional virtio-magma device.</p>

</td>
        </tr><tr id="GuestConfig.default_net">
            <td>14</td>
            <td><code>default_net</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether to add a default network device (assumed if absent).</p>

</td>
        </tr><tr id="GuestConfig.virtio_balloon">
            <td>15</td>
            <td><code>virtio_balloon</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Enable virtio-balloon (assumed if absent).</p>

</td>
        </tr><tr id="GuestConfig.virtio_console">
            <td>16</td>
            <td><code>virtio_console</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Enable virtio-console (assumed if absent).</p>

</td>
        </tr><tr id="GuestConfig.virtio_gpu">
            <td>17</td>
            <td><code>virtio_gpu</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Enable virtio-gpu (assumed if absent).</p>

</td>
        </tr><tr id="GuestConfig.virtio_rng">
            <td>18</td>
            <td><code>virtio_rng</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Enable virtio-rng (assumed if absent).</p>

</td>
        </tr><tr id="GuestConfig.virtio_vsock">
            <td>19</td>
            <td><code>virtio_vsock</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Enable virtio-vsock (assumed if absent).</p>

</td>
        </tr></table>



## **UNIONS**

### Guest_GetConsole_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Guest_GetConsole_Result data-text="Guest_GetConsole_Result"}
*Defined in [fuchsia.virtualization/guest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest.fidl;l=18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Guest_GetConsole_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Guest_GetConsole_Response'>Guest_GetConsole_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Guest_GetConsole_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="HOST_CID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/vsock.fidl;l=12">HOST_CID</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p><code>HOST_CID</code> is the reserved context ID (CID) of the host.</p>
<p>CIDs for guests are assigned by the Manager and can be found in the
corresponding <code>InstanceInfo</code> structure.</p>

</td>
        </tr>
    <tr id="MAX_BLOCK_DEVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=12">MAX_BLOCK_DEVICES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_BLOCK_DEVICE_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=10">MAX_BLOCK_DEVICE_ID</a></td>
            <td>
                    <code>20</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_INTERRUPTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=14">MAX_INTERRUPTS</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_MEMORY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=11">MAX_MEMORY</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NET_DEVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.virtualization/guest_config.fidl;l=13">MAX_NET_DEVICES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



