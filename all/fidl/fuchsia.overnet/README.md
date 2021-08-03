<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.overnet



## **PROTOCOLS**

## HostOvernet {#HostOvernet}
*Defined in [fuchsia.overnet/overnet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet/overnet.fidl;l=61)*

<p>Protocol spoken by the host implementation to access various sub-interfaces.</p>


### ConnectMeshController {#HostOvernet.ConnectMeshController}



#### Request {#HostOvernet.ConnectMeshController_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>svc</code></td>
            <td>
                <code>request&lt;<a class='link' href='#MeshController'>MeshController</a>&gt;</code>
            </td>
        </tr></table>



### ConnectServiceConsumer {#HostOvernet.ConnectServiceConsumer}



#### Request {#HostOvernet.ConnectServiceConsumer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>svc</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ServiceConsumer'>ServiceConsumer</a>&gt;</code>
            </td>
        </tr></table>



### ConnectServicePublisher {#HostOvernet.ConnectServicePublisher}



#### Request {#HostOvernet.ConnectServicePublisher_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>svc</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ServicePublisher'>ServicePublisher</a>&gt;</code>
            </td>
        </tr></table>



## MeshController {#MeshController}
*Defined in [fuchsia.overnet/overnet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet/overnet.fidl;l=43)*

<p>Interfaces applicable to controlling an Overnet mesh</p>


### AttachSocketLink {#MeshController.AttachSocketLink}

<p>Attach a socket as a new link.</p>


#### Request {#MeshController.AttachSocketLink_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>



## ServiceConsumer {#ServiceConsumer}
*Defined in [fuchsia.overnet/overnet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet/overnet.fidl;l=14)*

<p>Interfaces applicable to consuming services from other devices</p>


### ConnectToService {#ServiceConsumer.ConnectToService}

<p>Connect <code>chan</code> to some external service on <code>node</code> with name <code>service_name</code>.</p>


#### Request {#ServiceConsumer.ConnectToService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>node</code></td>
            <td>
                <code><a class='link' href='../fuchsia.overnet.protocol/'>fuchsia.overnet.protocol</a>/<a class='link' href='../fuchsia.overnet.protocol/#NodeId'>NodeId</a></code>
            </td>
        </tr><tr>
            <td><code>service_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>chan</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### ListPeers {#ServiceConsumer.ListPeers}

<p>Returns a list of all peers that are connected to this Overnet.
If this list has not been updated since the last call to this method, it waits until
new data is available.
Concurrent calls to ListPeers will result in channel closure.</p>


#### Request {#ServiceConsumer.ListPeers_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ServiceConsumer.ListPeers_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Peer'>Peer</a>&gt;</code>
            </td>
        </tr></table>

## ServiceProvider {#ServiceProvider}
*Defined in [fuchsia.overnet/overnet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet/overnet.fidl;l=51)*

<p>A ServiceProvider is a factory for one service.</p>


### ConnectToService {#ServiceProvider.ConnectToService}

<p>Connect <code>chan</code> to the service (called in response to Overnet.ConnectToService).
<code>info</code> provides additional data about the connection request.</p>


#### Request {#ServiceProvider.ConnectToService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>chan</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>



## ServicePublisher {#ServicePublisher}
*Defined in [fuchsia.overnet/overnet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet/overnet.fidl;l=32)*

<p>Interfaces applicable to sharing services with ServiceConsumer's</p>


### PublishService {#ServicePublisher.PublishService}

<p>Register a new service to be exported by Overnet.
If an existing service has the same <code>service_name</code>, it's replaced by this service.</p>


#### Request {#ServicePublisher.PublishService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>service_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>provider</code></td>
            <td>
                <code><a class='link' href='#ServiceProvider'>ServiceProvider</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### Peer  {#Peer data-text="Peer"}
*Defined in [fuchsia.overnet/overnet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet/overnet.fidl;l=74)*

<p>A <code>Peer</code> describes one device on the Overnet mesh.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Peer.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.overnet.protocol/'>fuchsia.overnet.protocol</a>/<a class='link' href='../fuchsia.overnet.protocol/#NodeId'>NodeId</a></code>
            </td>
            <td><p>The address of the peer on the Overnet mesh.</p>

</td>
            <td>No default</td>
        </tr><tr id="Peer.is_self">
            <td><code>is_self</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>A special peer is returned for this device, and is marked with <code>is_self</code> true.</p>

</td>
            <td>No default</td>
        </tr><tr id="Peer.description">
            <td><code>description</code></td>
            <td>
                <code><a class='link' href='../fuchsia.overnet.protocol/'>fuchsia.overnet.protocol</a>/<a class='link' href='../fuchsia.overnet.protocol/#PeerDescription'>PeerDescription</a></code>
            </td>
            <td><p>A description of the peer (includes, for example, a service list).</p>

</td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### ConnectionInfo  {#ConnectionInfo data-text="ConnectionInfo"}


*Defined in [fuchsia.overnet/overnet.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.overnet/overnet.fidl;l=84)*

<p>Information provided to a ServiceProvider about an incoming connection.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ConnectionInfo.peer">
            <td>1</td>
            <td><code>peer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.overnet.protocol/'>fuchsia.overnet.protocol</a>/<a class='link' href='../fuchsia.overnet.protocol/#NodeId'>NodeId</a></code>
            </td>
            <td><p>The peer address initiating this connection.</p>

</td>
        </tr></table>









