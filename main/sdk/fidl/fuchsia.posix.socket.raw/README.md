<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.posix.socket.raw

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


## **PROTOCOLS**

## Provider {#Provider}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=35)*
<p>A raw network socket provider.</p>


### Socket {#Provider.Socket}

<p>Requests a raw socket.</p>



#### Request {#Provider.Socket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#Domain'>Domain</a></code>
            </td>
        </tr>
        <tr>
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#ProtocolAssociation'>ProtocolAssociation</a></code>
            </td>
        </tr>
</table>


#### Response {#Provider.Socket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Provider_Socket_Result'>Provider_Socket_Result</a></code>
            </td>
        </tr>
</table>

### SocketWithOptions {#Provider.SocketWithOptions}

<p>Requests a raw socket with creation options.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Provider.SocketWithOptions_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#Domain'>Domain</a></code>
            </td>
        </tr>
        <tr>
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#ProtocolAssociation'>ProtocolAssociation</a></code>
            </td>
        </tr>
        <tr>
            <td><code>opts</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#SocketCreationOptions'>SocketCreationOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Provider.SocketWithOptions_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Provider_SocketWithOptions_Result'>Provider_SocketWithOptions_Result</a></code>
            </td>
        </tr>
</table>

## Socket {#Socket}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=103)*
<p>A raw network socket.</p>
<p>Once a socket has been retrieved from a provider, this interface is then
used to further configure and use the socket. This interface is essentially
POSIX.</p>
<p>All methods on this type are nonblocking; their exact behaviors match their
Linux counterparts.</p>
<p><em>Warning:</em> This protocol is not yet ready for direct use by clients.
Instead, clients should use the BSD sockets API to interact with sockets.
We plan to change this protocol substantially and clients that couple
directly to this protocol will make those changes more difficult.</p>


### AddIpMembership {#Socket.AddIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_ADD_MEMBERSHIP</code></p>



#### Request {#Socket.AddIpMembership_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.AddIpMembership_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_AddIpMembership_Result'>BaseNetworkSocket_AddIpMembership_Result</a></code>
            </td>
        </tr>
</table>

### AddIpv6Membership {#Socket.AddIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_ADD_MEMBERSHIP</code>.</p>



#### Request {#Socket.AddIpv6Membership_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.AddIpv6Membership_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_AddIpv6Membership_Result'>BaseNetworkSocket_AddIpv6Membership_Result</a></code>
            </td>
        </tr>
</table>

### Bind {#Socket.Bind}

<p>Sets the local address used for the socket.</p>



#### Request {#Socket.Bind_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.Bind_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_Bind_Result'>BaseNetworkSocket_Bind_Result</a></code>
            </td>
        </tr>
</table>

### Clone {#Socket.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#Socket.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Close {#Socket.Close}

<p>Terminates the connection.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.</p>
<p>Servers, after sending the status response, should close the connection
regardless of status and without sending an epitaph.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without knowing when the close has completed or its
status.</p>



#### Request {#Socket.Close_Request}

&lt;EMPTY&gt;


#### Response {#Socket.Close_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Closeable_Close_Result'>Closeable_Close_Result</a></code>
            </td>
        </tr>
</table>

### Connect {#Socket.Connect}

<p>Initiates a connection to a remote address.</p>



#### Request {#Socket.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.Connect_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_Connect_Result'>BaseNetworkSocket_Connect_Result</a></code>
            </td>
        </tr>
</table>

### Describe {#Socket.Describe}




#### Request {#Socket.Describe_Request}

&lt;EMPTY&gt;


#### Response {#Socket.Describe_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SocketDescribeResponse'>SocketDescribeResponse</a></code>
            </td>
        </tr>
</table>

### Disconnect {#Socket.Disconnect}

<p>Clears connection information from this socket.</p>



#### Request {#Socket.Disconnect_Request}

&lt;EMPTY&gt;


#### Response {#Socket.Disconnect_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_Disconnect_Result'>BaseNetworkSocket_Disconnect_Result</a></code>
            </td>
        </tr>
</table>

### DropIpMembership {#Socket.DropIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_DROP_MEMBERSHIP</code></p>



#### Request {#Socket.DropIpMembership_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.DropIpMembership_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_DropIpMembership_Result'>BaseNetworkSocket_DropIpMembership_Result</a></code>
            </td>
        </tr>
</table>

### DropIpv6Membership {#Socket.DropIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_DROP_MEMBERSHIP</code>.</p>



#### Request {#Socket.DropIpv6Membership_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.DropIpv6Membership_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_DropIpv6Membership_Result'>BaseNetworkSocket_DropIpv6Membership_Result</a></code>
            </td>
        </tr>
</table>

### GetAcceptConn {#Socket.GetAcceptConn}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ACCEPTCONN</code>.</p>



#### Request {#Socket.GetAcceptConn_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetAcceptConn_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetAcceptConn_Result'>BaseSocket_GetAcceptConn_Result</a></code>
            </td>
        </tr>
</table>

### GetBindToDevice {#Socket.GetBindToDevice}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>



#### Request {#Socket.GetBindToDevice_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetBindToDevice_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetBindToDevice_Result'>BaseSocket_GetBindToDevice_Result</a></code>
            </td>
        </tr>
</table>

### GetBindToInterfaceIndex {#Socket.GetBindToInterfaceIndex}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTOIFINDEX</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>



#### Request {#Socket.GetBindToInterfaceIndex_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetBindToInterfaceIndex_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetBindToInterfaceIndex_Result'>BaseSocket_GetBindToInterfaceIndex_Result</a></code>
            </td>
        </tr>
</table>

### GetBroadcast {#Socket.GetBroadcast}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>



#### Request {#Socket.GetBroadcast_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetBroadcast_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetBroadcast_Result'>BaseSocket_GetBroadcast_Result</a></code>
            </td>
        </tr>
</table>

### GetCookie {#Socket.GetCookie}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_COOKIE</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Socket.GetCookie_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetCookie_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetCookie_Result'>BaseSocket_GetCookie_Result</a></code>
            </td>
        </tr>
</table>

### GetError {#Socket.GetError}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ERROR</code>.
Returns the last error if there is an error set on the socket.</p>



#### Request {#Socket.GetError_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetError_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetError_Result'>BaseSocket_GetError_Result</a></code>
            </td>
        </tr>
</table>

### GetIcmpv6Filter {#Socket.GetIcmpv6Filter}

<p>Get <code>SOL_ICMPV6</code> -&gt; <code>ICMP6_FILTER</code>.</p>



#### Request {#Socket.GetIcmpv6Filter_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIcmpv6Filter_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_GetIcmpv6Filter_Result'>Socket_GetIcmpv6Filter_Result</a></code>
            </td>
        </tr>
</table>

### GetInfo {#Socket.GetInfo}

<p>Retrieves creation information from the socket.</p>
<ul>
<li>response <code>domain</code> the socket's associated domain.</li>
<li>response <code>proto</code> the socket's associated protocol.</li>
</ul>



#### Request {#Socket.GetInfo_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_GetInfo_Result'>Socket_GetInfo_Result</a></code>
            </td>
        </tr>
</table>

### GetIpHeaderIncluded {#Socket.GetIpHeaderIncluded}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_HDRINCL</code>.</p>



#### Request {#Socket.GetIpHeaderIncluded_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpHeaderIncluded_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_GetIpHeaderIncluded_Result'>Socket_GetIpHeaderIncluded_Result</a></code>
            </td>
        </tr>
</table>

### GetIpMulticastInterface {#Socket.GetIpMulticastInterface}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>



#### Request {#Socket.GetIpMulticastInterface_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpMulticastInterface_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpMulticastInterface_Result'>BaseNetworkSocket_GetIpMulticastInterface_Result</a></code>
            </td>
        </tr>
</table>

### GetIpMulticastLoopback {#Socket.GetIpMulticastLoopback}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>



#### Request {#Socket.GetIpMulticastLoopback_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpMulticastLoopback_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpMulticastLoopback_Result'>BaseNetworkSocket_GetIpMulticastLoopback_Result</a></code>
            </td>
        </tr>
</table>

### GetIpMulticastTtl {#Socket.GetIpMulticastTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>



#### Request {#Socket.GetIpMulticastTtl_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpMulticastTtl_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpMulticastTtl_Result'>BaseNetworkSocket_GetIpMulticastTtl_Result</a></code>
            </td>
        </tr>
</table>

### GetIpPacketInfo {#Socket.GetIpPacketInfo}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>



#### Request {#Socket.GetIpPacketInfo_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpPacketInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpPacketInfo_Result'>BaseNetworkSocket_GetIpPacketInfo_Result</a></code>
            </td>
        </tr>
</table>

### GetIpReceiveOriginalDestinationAddress {#Socket.GetIpReceiveOriginalDestinationAddress}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVORIGDSTADDR</code></p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>



#### Request {#Socket.GetIpReceiveOriginalDestinationAddress_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpReceiveOriginalDestinationAddress_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpReceiveOriginalDestinationAddress_Result'>BaseNetworkSocket_GetIpReceiveOriginalDestinationAddress_Result</a></code>
            </td>
        </tr>
</table>

### GetIpReceiveTtl {#Socket.GetIpReceiveTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVTTL</code>.</p>



#### Request {#Socket.GetIpReceiveTtl_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpReceiveTtl_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpReceiveTtl_Result'>BaseNetworkSocket_GetIpReceiveTtl_Result</a></code>
            </td>
        </tr>
</table>

### GetIpReceiveTypeOfService {#Socket.GetIpReceiveTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>



#### Request {#Socket.GetIpReceiveTypeOfService_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpReceiveTypeOfService_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpReceiveTypeOfService_Result'>BaseNetworkSocket_GetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr>
</table>

### GetIpTransparent {#Socket.GetIpTransparent}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TRANSPARENT</code></p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>



#### Request {#Socket.GetIpTransparent_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpTransparent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpTransparent_Result'>BaseNetworkSocket_GetIpTransparent_Result</a></code>
            </td>
        </tr>
</table>

### GetIpTtl {#Socket.GetIpTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>



#### Request {#Socket.GetIpTtl_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpTtl_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpTtl_Result'>BaseNetworkSocket_GetIpTtl_Result</a></code>
            </td>
        </tr>
</table>

### GetIpTypeOfService {#Socket.GetIpTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>



#### Request {#Socket.GetIpTypeOfService_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpTypeOfService_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpTypeOfService_Result'>BaseNetworkSocket_GetIpTypeOfService_Result</a></code>
            </td>
        </tr>
</table>

### GetIpv6Checksum {#Socket.GetIpv6Checksum}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_CHECKSUM</code>.</p>



#### Request {#Socket.GetIpv6Checksum_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpv6Checksum_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_GetIpv6Checksum_Result'>Socket_GetIpv6Checksum_Result</a></code>
            </td>
        </tr>
</table>

### GetIpv6MulticastHops {#Socket.GetIpv6MulticastHops}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>



#### Request {#Socket.GetIpv6MulticastHops_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpv6MulticastHops_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpv6MulticastHops_Result'>BaseNetworkSocket_GetIpv6MulticastHops_Result</a></code>
            </td>
        </tr>
</table>

### GetIpv6MulticastInterface {#Socket.GetIpv6MulticastInterface}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>



#### Request {#Socket.GetIpv6MulticastInterface_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpv6MulticastInterface_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpv6MulticastInterface_Result'>BaseNetworkSocket_GetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr>
</table>

### GetIpv6MulticastLoopback {#Socket.GetIpv6MulticastLoopback}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>



#### Request {#Socket.GetIpv6MulticastLoopback_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpv6MulticastLoopback_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpv6MulticastLoopback_Result'>BaseNetworkSocket_GetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr>
</table>

### GetIpv6Only {#Socket.GetIpv6Only}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>



#### Request {#Socket.GetIpv6Only_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpv6Only_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpv6Only_Result'>BaseNetworkSocket_GetIpv6Only_Result</a></code>
            </td>
        </tr>
</table>

### GetIpv6ReceiveHopLimit {#Socket.GetIpv6ReceiveHopLimit}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVHOPLIMIT</code>.</p>



#### Request {#Socket.GetIpv6ReceiveHopLimit_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpv6ReceiveHopLimit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpv6ReceiveHopLimit_Result'>BaseNetworkSocket_GetIpv6ReceiveHopLimit_Result</a></code>
            </td>
        </tr>
</table>

### GetIpv6ReceivePacketInfo {#Socket.GetIpv6ReceivePacketInfo}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVPKTINFO</code>.</p>



#### Request {#Socket.GetIpv6ReceivePacketInfo_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpv6ReceivePacketInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpv6ReceivePacketInfo_Result'>BaseNetworkSocket_GetIpv6ReceivePacketInfo_Result</a></code>
            </td>
        </tr>
</table>

### GetIpv6ReceiveTrafficClass {#Socket.GetIpv6ReceiveTrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>



#### Request {#Socket.GetIpv6ReceiveTrafficClass_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpv6ReceiveTrafficClass_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr>
</table>

### GetIpv6TrafficClass {#Socket.GetIpv6TrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code>.</p>



#### Request {#Socket.GetIpv6TrafficClass_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpv6TrafficClass_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpv6TrafficClass_Result'>BaseNetworkSocket_GetIpv6TrafficClass_Result</a></code>
            </td>
        </tr>
</table>

### GetIpv6UnicastHops {#Socket.GetIpv6UnicastHops}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_UNICAST_HOPS</code>.</p>



#### Request {#Socket.GetIpv6UnicastHops_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetIpv6UnicastHops_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetIpv6UnicastHops_Result'>BaseNetworkSocket_GetIpv6UnicastHops_Result</a></code>
            </td>
        </tr>
</table>

### GetKeepAlive {#Socket.GetKeepAlive}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>



#### Request {#Socket.GetKeepAlive_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetKeepAlive_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetKeepAlive_Result'>BaseSocket_GetKeepAlive_Result</a></code>
            </td>
        </tr>
</table>

### GetLinger {#Socket.GetLinger}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>



#### Request {#Socket.GetLinger_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetLinger_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetLinger_Result'>BaseSocket_GetLinger_Result</a></code>
            </td>
        </tr>
</table>

### GetMark {#Socket.GetMark}

<p>Like getting <code>SOL_SOCKET</code> -&gt; <code>SO_MARK</code>. The major difference is that
unlike the standard SO_MARK, this API has multiple mark domains and each
mark can be retrieved independently in each domain.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Socket.GetMark_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MarkDomain'>MarkDomain</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.GetMark_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetMark_Result'>BaseSocket_GetMark_Result</a></code>
            </td>
        </tr>
</table>

### GetNoCheck {#Socket.GetNoCheck}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>



#### Request {#Socket.GetNoCheck_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetNoCheck_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetNoCheck_Result'>BaseSocket_GetNoCheck_Result</a></code>
            </td>
        </tr>
</table>

### GetOriginalDestination {#Socket.GetOriginalDestination}

<p>Get <code>SOL_IP</code> -&gt; <code>SO_ORIGINAL_DST</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>



#### Request {#Socket.GetOriginalDestination_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetOriginalDestination_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetOriginalDestination_Result'>BaseNetworkSocket_GetOriginalDestination_Result</a></code>
            </td>
        </tr>
</table>

### GetOutOfBandInline {#Socket.GetOutOfBandInline}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>



#### Request {#Socket.GetOutOfBandInline_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetOutOfBandInline_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetOutOfBandInline_Result'>BaseSocket_GetOutOfBandInline_Result</a></code>
            </td>
        </tr>
</table>

### GetPeerName {#Socket.GetPeerName}

<p>Retrieves the remote socket address.</p>



#### Request {#Socket.GetPeerName_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetPeerName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetPeerName_Result'>BaseNetworkSocket_GetPeerName_Result</a></code>
            </td>
        </tr>
</table>

### GetReceiveBuffer {#Socket.GetReceiveBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>



#### Request {#Socket.GetReceiveBuffer_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetReceiveBuffer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetReceiveBuffer_Result'>BaseSocket_GetReceiveBuffer_Result</a></code>
            </td>
        </tr>
</table>

### GetReuseAddress {#Socket.GetReuseAddress}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>



#### Request {#Socket.GetReuseAddress_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetReuseAddress_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetReuseAddress_Result'>BaseSocket_GetReuseAddress_Result</a></code>
            </td>
        </tr>
</table>

### GetReusePort {#Socket.GetReusePort}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>



#### Request {#Socket.GetReusePort_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetReusePort_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetReusePort_Result'>BaseSocket_GetReusePort_Result</a></code>
            </td>
        </tr>
</table>

### GetSendBuffer {#Socket.GetSendBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>



#### Request {#Socket.GetSendBuffer_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetSendBuffer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetSendBuffer_Result'>BaseSocket_GetSendBuffer_Result</a></code>
            </td>
        </tr>
</table>

### GetSockName {#Socket.GetSockName}

<p>Retrieves the local socket address.</p>



#### Request {#Socket.GetSockName_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetSockName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_GetSockName_Result'>BaseNetworkSocket_GetSockName_Result</a></code>
            </td>
        </tr>
</table>

### GetTimestamp {#Socket.GetTimestamp}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code> or <code>SO_TIMESTAMPNS</code>.</p>



#### Request {#Socket.GetTimestamp_Request}

&lt;EMPTY&gt;


#### Response {#Socket.GetTimestamp_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetTimestamp_Result'>BaseSocket_GetTimestamp_Result</a></code>
            </td>
        </tr>
</table>

### Query {#Socket.Query}




#### Request {#Socket.Query_Request}

&lt;EMPTY&gt;


#### Response {#Socket.Query_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>

### RecvMsg {#Socket.RecvMsg}

<p>Receives a message from the socket.</p>
<ul>
<li>request <code>want_addr</code> request message's source address information to
be returned.</li>
<li>request <code>data_len</code> the maximum allowed length of the response data
buffer.</li>
<li>request <code>want_control</code> request ancillary data to be returned.</li>
<li>request <code>flags</code> flags for the receive request.</li>
</ul>
<ul>
<li>response <code>addr</code> the message's source address information, if
requested.</li>
<li>response <code>data</code> the message.</li>
<li>response <code>control</code> control messages, if requested.</li>
<li>response <code>truncated</code> indicates whether or not the returned message
was truncated.</li>
</ul>



#### Request {#Socket.RecvMsg_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>want_addr</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>data_len</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>want_control</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#RecvMsgFlags'>RecvMsgFlags</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.RecvMsg_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_RecvMsg_Result'>Socket_RecvMsg_Result</a></code>
            </td>
        </tr>
</table>

### SendMsg {#Socket.SendMsg}

<p>Sends a message on the socket.</p>
<ul>
<li>request <code>addr</code> the address to send the message to. If unset, will
send to the connected peer.</li>
<li>request <code>data</code> the message.</li>
<li>request <code>control</code> ancillary data.</li>
<li>request <code>flags</code> flags for the send request.</li>
</ul>



#### Request {#Socket.SendMsg_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a>?</code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>control</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#NetworkSocketSendControlData'>NetworkSocketSendControlData</a></code>
            </td>
        </tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#SendMsgFlags'>SendMsgFlags</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SendMsg_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_SendMsg_Result'>Socket_SendMsg_Result</a></code>
            </td>
        </tr>
</table>

### SetBindToDevice {#Socket.SetBindToDevice}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>



#### Request {#Socket.SetBindToDevice_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#Name'>Name</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetBindToDevice_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetBindToDevice_Result'>BaseSocket_SetBindToDevice_Result</a></code>
            </td>
        </tr>
</table>

### SetBindToInterfaceIndex {#Socket.SetBindToInterfaceIndex}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTOIFINDEX</code>.
If <code>value</code> is 0, this clears the bound interface.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>



#### Request {#Socket.SetBindToInterfaceIndex_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#InterfaceId'>InterfaceId</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetBindToInterfaceIndex_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetBindToInterfaceIndex_Result'>BaseSocket_SetBindToInterfaceIndex_Result</a></code>
            </td>
        </tr>
</table>

### SetBroadcast {#Socket.SetBroadcast}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>



#### Request {#Socket.SetBroadcast_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetBroadcast_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetBroadcast_Result'>BaseSocket_SetBroadcast_Result</a></code>
            </td>
        </tr>
</table>

### SetIcmpv6Filter {#Socket.SetIcmpv6Filter}

<p>Set <code>SOL_ICMPV6</code> -&gt; <code>ICMP6_FILTER</code>.</p>



#### Request {#Socket.SetIcmpv6Filter_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>filter</code></td>
            <td>
                <code><a class='link' href='#Icmpv6Filter'>Icmpv6Filter</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIcmpv6Filter_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_SetIcmpv6Filter_Result'>Socket_SetIcmpv6Filter_Result</a></code>
            </td>
        </tr>
</table>

### SetIpHeaderIncluded {#Socket.SetIpHeaderIncluded}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_HDRINCL</code>.</p>



#### Request {#Socket.SetIpHeaderIncluded_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpHeaderIncluded_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_SetIpHeaderIncluded_Result'>Socket_SetIpHeaderIncluded_Result</a></code>
            </td>
        </tr>
</table>

### SetIpMulticastInterface {#Socket.SetIpMulticastInterface}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>



#### Request {#Socket.SetIpMulticastInterface_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#InterfaceId'>InterfaceId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpMulticastInterface_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpMulticastInterface_Result'>BaseNetworkSocket_SetIpMulticastInterface_Result</a></code>
            </td>
        </tr>
</table>

### SetIpMulticastLoopback {#Socket.SetIpMulticastLoopback}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>



#### Request {#Socket.SetIpMulticastLoopback_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpMulticastLoopback_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpMulticastLoopback_Result'>BaseNetworkSocket_SetIpMulticastLoopback_Result</a></code>
            </td>
        </tr>
</table>

### SetIpMulticastTtl {#Socket.SetIpMulticastTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>



#### Request {#Socket.SetIpMulticastTtl_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpMulticastTtl_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpMulticastTtl_Result'>BaseNetworkSocket_SetIpMulticastTtl_Result</a></code>
            </td>
        </tr>
</table>

### SetIpPacketInfo {#Socket.SetIpPacketInfo}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>



#### Request {#Socket.SetIpPacketInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpPacketInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpPacketInfo_Result'>BaseNetworkSocket_SetIpPacketInfo_Result</a></code>
            </td>
        </tr>
</table>

### SetIpReceiveOriginalDestinationAddress {#Socket.SetIpReceiveOriginalDestinationAddress}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_RECVORIGDSTADDR</code></p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>



#### Request {#Socket.SetIpReceiveOriginalDestinationAddress_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpReceiveOriginalDestinationAddress_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpReceiveOriginalDestinationAddress_Result'>BaseNetworkSocket_SetIpReceiveOriginalDestinationAddress_Result</a></code>
            </td>
        </tr>
</table>

### SetIpReceiveTtl {#Socket.SetIpReceiveTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_RECVTTL</code>.</p>



#### Request {#Socket.SetIpReceiveTtl_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpReceiveTtl_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpReceiveTtl_Result'>BaseNetworkSocket_SetIpReceiveTtl_Result</a></code>
            </td>
        </tr>
</table>

### SetIpReceiveTypeOfService {#Socket.SetIpReceiveTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>



#### Request {#Socket.SetIpReceiveTypeOfService_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpReceiveTypeOfService_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpReceiveTypeOfService_Result'>BaseNetworkSocket_SetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr>
</table>

### SetIpTransparent {#Socket.SetIpTransparent}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TRANSPARENT</code></p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>



#### Request {#Socket.SetIpTransparent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpTransparent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpTransparent_Result'>BaseNetworkSocket_SetIpTransparent_Result</a></code>
            </td>
        </tr>
</table>

### SetIpTtl {#Socket.SetIpTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>



#### Request {#Socket.SetIpTtl_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpTtl_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpTtl_Result'>BaseNetworkSocket_SetIpTtl_Result</a></code>
            </td>
        </tr>
</table>

### SetIpTypeOfService {#Socket.SetIpTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>



#### Request {#Socket.SetIpTypeOfService_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpTypeOfService_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpTypeOfService_Result'>BaseNetworkSocket_SetIpTypeOfService_Result</a></code>
            </td>
        </tr>
</table>

### SetIpv6Checksum {#Socket.SetIpv6Checksum}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_CHECKSUM</code>.</p>



#### Request {#Socket.SetIpv6Checksum_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#Ipv6ChecksumConfiguration'>Ipv6ChecksumConfiguration</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpv6Checksum_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Socket_SetIpv6Checksum_Result'>Socket_SetIpv6Checksum_Result</a></code>
            </td>
        </tr>
</table>

### SetIpv6MulticastHops {#Socket.SetIpv6MulticastHops}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>



#### Request {#Socket.SetIpv6MulticastHops_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpv6MulticastHops_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpv6MulticastHops_Result'>BaseNetworkSocket_SetIpv6MulticastHops_Result</a></code>
            </td>
        </tr>
</table>

### SetIpv6MulticastInterface {#Socket.SetIpv6MulticastInterface}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>



#### Request {#Socket.SetIpv6MulticastInterface_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#InterfaceId'>InterfaceId</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpv6MulticastInterface_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpv6MulticastInterface_Result'>BaseNetworkSocket_SetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr>
</table>

### SetIpv6MulticastLoopback {#Socket.SetIpv6MulticastLoopback}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>



#### Request {#Socket.SetIpv6MulticastLoopback_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpv6MulticastLoopback_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpv6MulticastLoopback_Result'>BaseNetworkSocket_SetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr>
</table>

### SetIpv6Only {#Socket.SetIpv6Only}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>



#### Request {#Socket.SetIpv6Only_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpv6Only_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpv6Only_Result'>BaseNetworkSocket_SetIpv6Only_Result</a></code>
            </td>
        </tr>
</table>

### SetIpv6ReceiveHopLimit {#Socket.SetIpv6ReceiveHopLimit}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVHOPLIMIT</code>.</p>



#### Request {#Socket.SetIpv6ReceiveHopLimit_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpv6ReceiveHopLimit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpv6ReceiveHopLimit_Result'>BaseNetworkSocket_SetIpv6ReceiveHopLimit_Result</a></code>
            </td>
        </tr>
</table>

### SetIpv6ReceivePacketInfo {#Socket.SetIpv6ReceivePacketInfo}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVPKTINFO</code>.</p>



#### Request {#Socket.SetIpv6ReceivePacketInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpv6ReceivePacketInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpv6ReceivePacketInfo_Result'>BaseNetworkSocket_SetIpv6ReceivePacketInfo_Result</a></code>
            </td>
        </tr>
</table>

### SetIpv6ReceiveTrafficClass {#Socket.SetIpv6ReceiveTrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>



#### Request {#Socket.SetIpv6ReceiveTrafficClass_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpv6ReceiveTrafficClass_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr>
</table>

### SetIpv6TrafficClass {#Socket.SetIpv6TrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code></p>



#### Request {#Socket.SetIpv6TrafficClass_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpv6TrafficClass_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpv6TrafficClass_Result'>BaseNetworkSocket_SetIpv6TrafficClass_Result</a></code>
            </td>
        </tr>
</table>

### SetIpv6UnicastHops {#Socket.SetIpv6UnicastHops}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_UNICAST_HOPS</code>.</p>



#### Request {#Socket.SetIpv6UnicastHops_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetIpv6UnicastHops_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_SetIpv6UnicastHops_Result'>BaseNetworkSocket_SetIpv6UnicastHops_Result</a></code>
            </td>
        </tr>
</table>

### SetKeepAlive {#Socket.SetKeepAlive}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>



#### Request {#Socket.SetKeepAlive_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetKeepAlive_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetKeepAlive_Result'>BaseSocket_SetKeepAlive_Result</a></code>
            </td>
        </tr>
</table>

### SetLinger {#Socket.SetLinger}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>



#### Request {#Socket.SetLinger_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>linger</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>length_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetLinger_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetLinger_Result'>BaseSocket_SetLinger_Result</a></code>
            </td>
        </tr>
</table>

### SetMark {#Socket.SetMark}

<p>Like setting <code>SOL_SOCKET</code> -&gt; <code>SO_MARK</code>. The major difference is that
unlike the standard SO_MARK, this API has multiple mark domains and each
mark can be set independently in each domain.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Socket.SetMark_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MarkDomain'>MarkDomain</a></code>
            </td>
        </tr>
        <tr>
            <td><code>mark</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#OptionalUint32'>OptionalUint32</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetMark_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetMark_Result'>BaseSocket_SetMark_Result</a></code>
            </td>
        </tr>
</table>

### SetNoCheck {#Socket.SetNoCheck}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>



#### Request {#Socket.SetNoCheck_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetNoCheck_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetNoCheck_Result'>BaseSocket_SetNoCheck_Result</a></code>
            </td>
        </tr>
</table>

### SetOutOfBandInline {#Socket.SetOutOfBandInline}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>



#### Request {#Socket.SetOutOfBandInline_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetOutOfBandInline_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetOutOfBandInline_Result'>BaseSocket_SetOutOfBandInline_Result</a></code>
            </td>
        </tr>
</table>

### SetReceiveBuffer {#Socket.SetReceiveBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>



#### Request {#Socket.SetReceiveBuffer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetReceiveBuffer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetReceiveBuffer_Result'>BaseSocket_SetReceiveBuffer_Result</a></code>
            </td>
        </tr>
</table>

### SetReuseAddress {#Socket.SetReuseAddress}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>



#### Request {#Socket.SetReuseAddress_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetReuseAddress_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetReuseAddress_Result'>BaseSocket_SetReuseAddress_Result</a></code>
            </td>
        </tr>
</table>

### SetReusePort {#Socket.SetReusePort}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>



#### Request {#Socket.SetReusePort_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#ReusePortOption'>ReusePortOption</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetReusePort_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetReusePort_Result'>BaseSocket_SetReusePort_Result</a></code>
            </td>
        </tr>
</table>

### SetReusePortDeprecated {#Socket.SetReusePortDeprecated}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: NEXT</span> <span class="fidl-attribute fidl-version">Added: NEXT</span></div>



#### Request {#Socket.SetReusePortDeprecated_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetReusePortDeprecated_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetReusePortDeprecated_Result'>BaseSocket_SetReusePortDeprecated_Result</a></code>
            </td>
        </tr>
</table>

### SetSendBuffer {#Socket.SetSendBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>



#### Request {#Socket.SetSendBuffer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetSendBuffer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetSendBuffer_Result'>BaseSocket_SetSendBuffer_Result</a></code>
            </td>
        </tr>
</table>

### SetTimestamp {#Socket.SetTimestamp}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code> or <code>SO_TIMESTAMPNS</code>.</p>



#### Request {#Socket.SetTimestamp_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#TimestampOption'>TimestampOption</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.SetTimestamp_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetTimestamp_Result'>BaseSocket_SetTimestamp_Result</a></code>
            </td>
        </tr>
</table>

### Shutdown {#Socket.Shutdown}

<p>Shuts down part of the socket.</p>



#### Request {#Socket.Shutdown_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr>
</table>


#### Response {#Socket.Shutdown_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseNetworkSocket_Shutdown_Result'>BaseNetworkSocket_Shutdown_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Empty  {#Empty data-text="Empty"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=12)*

&lt;EMPTY&gt;

### Icmpv6Filter  {#Icmpv6Filter data-text="Icmpv6Filter"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=56)*
<p>A filter for ICMPv6 types.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Icmpv6Filter.blocked_types">
            <td><code>blocked_types</code></td>
            <td>
                <code>array&lt;uint32,&nbsp;8&gt;</code>
            </td>
            <td><p>Indicates whether or not an ICMPv6 type should be blocked.</p>
<p>Each bit index encodes an ICMPv6 type; bit 0 in <code>blocked_types[0]</code> holds
the flag for ICMPv6 type 0 and bit 31 in <code>blocked_types[7]</code> holds the
flag for ICMPv6 type 255.</p>
<p>Equivalent to Linux's <code>icmp6_filter.icmp6_filt</code>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Provider_SocketWithOptions_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Provider_SocketWithOptions_Response data-text="Provider_SocketWithOptions_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=50)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Provider_SocketWithOptions_Response.s">
            <td><code>s</code></td>
            <td>
                <code>client_end:<a class='link' href='#Socket'>Socket</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Provider_Socket_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Provider_Socket_Response data-text="Provider_Socket_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=40)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Provider_Socket_Response.s">
            <td><code>s</code></td>
            <td>
                <code>client_end:<a class='link' href='#Socket'>Socket</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Socket_GetIcmpv6Filter_Response  {#Socket_GetIcmpv6Filter_Response data-text="Socket_GetIcmpv6Filter_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=175)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Socket_GetIcmpv6Filter_Response.filter">
            <td><code>filter</code></td>
            <td>
                <code><a class='link' href='#Icmpv6Filter'>Icmpv6Filter</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Socket_GetInfo_Response  {#Socket_GetInfo_Response data-text="Socket_GetInfo_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=156)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Socket_GetInfo_Response.domain">
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#Domain'>Domain</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Socket_GetInfo_Response.proto">
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#ProtocolAssociation'>ProtocolAssociation</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Socket_GetIpHeaderIncluded_Response  {#Socket_GetIpHeaderIncluded_Response data-text="Socket_GetIpHeaderIncluded_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=166)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Socket_GetIpHeaderIncluded_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Socket_GetIpv6Checksum_Response  {#Socket_GetIpv6Checksum_Response data-text="Socket_GetIpv6Checksum_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=184)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Socket_GetIpv6Checksum_Response.config">
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#Ipv6ChecksumConfiguration'>Ipv6ChecksumConfiguration</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Socket_RecvMsg_Response  {#Socket_RecvMsg_Response data-text="Socket_RecvMsg_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=131)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Socket_RecvMsg_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Socket_RecvMsg_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Socket_RecvMsg_Response.control">
            <td><code>control</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#NetworkSocketRecvControlData'>NetworkSocketRecvControlData</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Socket_RecvMsg_Response.truncated">
            <td><code>truncated</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Socket_SendMsg_Response  {#Socket_SendMsg_Response data-text="Socket_SendMsg_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=150)*

&lt;EMPTY&gt;

### Socket_SetIcmpv6Filter_Response  {#Socket_SetIcmpv6Filter_Response data-text="Socket_SetIcmpv6Filter_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=173)*

&lt;EMPTY&gt;

### Socket_SetIpHeaderIncluded_Response  {#Socket_SetIpHeaderIncluded_Response data-text="Socket_SetIpHeaderIncluded_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=164)*

&lt;EMPTY&gt;

### Socket_SetIpv6Checksum_Response  {#Socket_SetIpv6Checksum_Response data-text="Socket_SetIpv6Checksum_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=182)*

&lt;EMPTY&gt;



## **TABLES**

### SocketDescribeResponse [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SocketDescribeResponse data-text="SocketDescribeResponse"}


*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=106)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SocketDescribeResponse.event">
<td><h3 id="SocketDescribeResponse.event" class="add-link hide-from-toc">1</h3></td>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>Signals additional information about the state of the socket such as
readiness or shutdown-ness.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Ipv6ChecksumConfiguration [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Ipv6ChecksumConfiguration data-text="Ipv6ChecksumConfiguration"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=69)*
<p>IPv6 socket checksum configuration.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Ipv6ChecksumConfiguration.disabled">
<td><h3 id="Ipv6ChecksumConfiguration.disabled" class="add-link hide-from-toc">1</h3></td>
            <td><code>disabled</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Indicates that the stack should not calculate checksums for outgoing
packets and valiate checksums for incoming packets.</p>
</td>
        </tr>
        <tr id="Ipv6ChecksumConfiguration.offset">
<td><h3 id="Ipv6ChecksumConfiguration.offset" class="add-link hide-from-toc">2</h3></td>
            <td><code>offset</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Indicates that the stack should calculate checksums for outgoing packets
and validate checksums for incoming packets.</p>
<p><code>offset</code> indicates where the checksum is found in the IPv6 packet's
payload.</p>
<p>The offset must be aligned to the size of an internet checksum as
specified in RFC 1071. That is, the offset must be 2-byte aligned.</p>
</td>
        </tr>
</table>

### ProtocolAssociation [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProtocolAssociation data-text="ProtocolAssociation"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=19)*
<p>The protocol a raw socket is associated with.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProtocolAssociation.unassociated">
<td><h3 id="ProtocolAssociation.unassociated" class="add-link hide-from-toc">1</h3></td>
            <td><code>unassociated</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Indicates no association with any protocol.</p>
<p>The socket will not receive packets. Sent packets must include the
network header.</p>
</td>
        </tr>
        <tr id="ProtocolAssociation.associated">
<td><h3 id="ProtocolAssociation.associated" class="add-link hide-from-toc">2</h3></td>
            <td><code>associated</code></td>
            <td>
                <code><a class='link' href='#Protocol'>Protocol</a></code>
            </td>
            <td><p>The associated protocol.</p>
<p>The socket may only send and receive network packets for the associated
protocol.</p>
</td>
        </tr>
</table>

### Provider_SocketWithOptions_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Provider_SocketWithOptions_Result data-text="Provider_SocketWithOptions_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=50)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Provider_SocketWithOptions_Result.response">
<td><h3 id="Provider_SocketWithOptions_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_SocketWithOptions_Response'>Provider_SocketWithOptions_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Provider_SocketWithOptions_Result.err">
<td><h3 id="Provider_SocketWithOptions_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Provider_Socket_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Provider_Socket_Result data-text="Provider_Socket_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=40)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Provider_Socket_Result.response">
<td><h3 id="Provider_Socket_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_Socket_Response'>Provider_Socket_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Provider_Socket_Result.err">
<td><h3 id="Provider_Socket_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_GetIcmpv6Filter_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_GetIcmpv6Filter_Result data-text="Socket_GetIcmpv6Filter_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=175)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_GetIcmpv6Filter_Result.response">
<td><h3 id="Socket_GetIcmpv6Filter_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_GetIcmpv6Filter_Response'>Socket_GetIcmpv6Filter_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_GetIcmpv6Filter_Result.err">
<td><h3 id="Socket_GetIcmpv6Filter_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_GetInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_GetInfo_Result data-text="Socket_GetInfo_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=156)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_GetInfo_Result.response">
<td><h3 id="Socket_GetInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_GetInfo_Response'>Socket_GetInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_GetInfo_Result.err">
<td><h3 id="Socket_GetInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_GetIpHeaderIncluded_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_GetIpHeaderIncluded_Result data-text="Socket_GetIpHeaderIncluded_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=166)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_GetIpHeaderIncluded_Result.response">
<td><h3 id="Socket_GetIpHeaderIncluded_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_GetIpHeaderIncluded_Response'>Socket_GetIpHeaderIncluded_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_GetIpHeaderIncluded_Result.err">
<td><h3 id="Socket_GetIpHeaderIncluded_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_GetIpv6Checksum_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_GetIpv6Checksum_Result data-text="Socket_GetIpv6Checksum_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=184)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_GetIpv6Checksum_Result.response">
<td><h3 id="Socket_GetIpv6Checksum_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_GetIpv6Checksum_Response'>Socket_GetIpv6Checksum_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_GetIpv6Checksum_Result.err">
<td><h3 id="Socket_GetIpv6Checksum_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_RecvMsg_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_RecvMsg_Result data-text="Socket_RecvMsg_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=131)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_RecvMsg_Result.response">
<td><h3 id="Socket_RecvMsg_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_RecvMsg_Response'>Socket_RecvMsg_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_RecvMsg_Result.err">
<td><h3 id="Socket_RecvMsg_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_SendMsg_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_SendMsg_Result data-text="Socket_SendMsg_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=150)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_SendMsg_Result.response">
<td><h3 id="Socket_SendMsg_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_SendMsg_Response'>Socket_SendMsg_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_SendMsg_Result.err">
<td><h3 id="Socket_SendMsg_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_SetIcmpv6Filter_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_SetIcmpv6Filter_Result data-text="Socket_SetIcmpv6Filter_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=173)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_SetIcmpv6Filter_Result.response">
<td><h3 id="Socket_SetIcmpv6Filter_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_SetIcmpv6Filter_Response'>Socket_SetIcmpv6Filter_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_SetIcmpv6Filter_Result.err">
<td><h3 id="Socket_SetIcmpv6Filter_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_SetIpHeaderIncluded_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_SetIpHeaderIncluded_Result data-text="Socket_SetIpHeaderIncluded_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=164)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_SetIpHeaderIncluded_Result.response">
<td><h3 id="Socket_SetIpHeaderIncluded_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_SetIpHeaderIncluded_Response'>Socket_SetIpHeaderIncluded_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_SetIpHeaderIncluded_Result.err">
<td><h3 id="Socket_SetIpHeaderIncluded_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Socket_SetIpv6Checksum_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Socket_SetIpv6Checksum_Result data-text="Socket_SetIpv6Checksum_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=182)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Socket_SetIpv6Checksum_Result.response">
<td><h3 id="Socket_SetIpv6Checksum_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_SetIpv6Checksum_Response'>Socket_SetIpv6Checksum_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Socket_SetIpv6Checksum_Result.err">
<td><h3 id="Socket_SetIpv6Checksum_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="SOCKET_PROTOCOL_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=87">SOCKET_PROTOCOL_NAME</a></td>
                    <td><code>fuchsia.posix.socket.raw/Socket</code></td>
                    <td><code>String</code></td>
            <td><p>Legacy protocol name. Use the generated discoverable protocol name instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 29</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Protocol">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=15">Protocol</a></td>
            <td>
                <code>uint8</code></td>
            <td><p>The protocol a raw socket may be associated with.</p>
</td>
        </tr>
</table>
