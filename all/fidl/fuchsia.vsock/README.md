<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.vsock



## **PROTOCOLS**

## Acceptor {#Acceptor}
*Defined in [fuchsia.vsock/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vsock/connector.fidl;l=38)*

<p>Interface presented by a listener to accept or reject connections</p>


### Accept {#Acceptor.Accept}

<p>The response is either a <code>ConnectionTransport</code> to indicate that the connection
is accepted, or none to indicate that it should be rejected.</p>


#### Request {#Acceptor.Accept_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.vsock/'>fuchsia.hardware.vsock</a>/<a class='link' href='../fuchsia.hardware.vsock/#Addr'>Addr</a></code>
            </td>
        </tr></table>


#### Response {#Acceptor.Accept_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>con</code></td>
            <td>
                <code><a class='link' href='#ConnectionTransport'>ConnectionTransport</a>?</code>
            </td>
        </tr></table>

## Connection {#Connection}
*Defined in [fuchsia.vsock/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vsock/connector.fidl;l=21)*

<p>Interface for manipulating the state of an active connection.</p>


### SendVmo {#Connection.SendVmo}

<p>Send a VMO. The reply indicates that the VMO send has finished and that
data may be queued on the socket again without causing races.</p>


#### Request {#Connection.SendVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>off</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>len</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Connection.SendVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Shutdown {#Connection.Shutdown}

<p>Trigger asynchronous shutdown. The underlying channel will be closed
once shutdown is complete. Shutdown has an implicit barrier as any already
queued sends will complete, but any additional sends will generate errors</p>


#### Request {#Connection.Shutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## Connector {#Connector}
*Defined in [fuchsia.vsock/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vsock/connector.fidl;l=52)*

<p>Exposed by a service that can act as a bridge to the underlying vsock driver and
provides the ability for listeners to be multiplexed by port and manages dynamic
port allocation for outbound connections.</p>


### Connect {#Connector.Connect}

<p>Attempt to establish a connection to the specified remote cid/port pair.
No local port is specified as an ephemeral one will automatically be allocated.</p>


#### Request {#Connector.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>remote_cid</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>remote_port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>con</code></td>
            <td>
                <code><a class='link' href='#ConnectionTransport'>ConnectionTransport</a></code>
            </td>
        </tr></table>


#### Response {#Connector.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>local_port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Listen {#Connector.Listen}

<p>Registers a listener for a local port. There can only be one listener for
a single port at a time.</p>


#### Request {#Connector.Listen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>local_port</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>acceptor</code></td>
            <td>
                <code><a class='link' href='#Acceptor'>Acceptor</a></code>
            </td>
        </tr></table>


#### Response {#Connector.Listen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ConnectionTransport [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectionTransport data-text="ConnectionTransport"}
*Defined in [fuchsia.vsock/connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vsock/connector.fidl;l=10)*

<p>Collection of objects that represent an open connection.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ConnectionTransport.data">
            <td><code>data</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p><code>data</code> socket that is ultimately given to the underlying vsock driver and
is where all incoming data can be received from.</p>

</td>
            <td>No default</td>
        </tr><tr id="ConnectionTransport.con">
            <td><code>con</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Connection'>Connection</a>&gt;</code>
            </td>
            <td><p><code>Connection</code> interface that is retained by a vsock service that can be
used to manipulate the state of a connection or perform more complex
operations than just sending and receiving on a socket.</p>

</td>
            <td>No default</td>
        </tr>
</table>













