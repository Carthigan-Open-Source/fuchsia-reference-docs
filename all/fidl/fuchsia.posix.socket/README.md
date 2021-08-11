<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.posix.socket



## **PROTOCOLS**

## BaseSocket {#BaseSocket}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=31)*

<p>A network socket.</p>
<p>Once a socket has been retrieved from a <code>Provider</code>, this interface is then used to further
configure and use the socket. This interface is essentially POSIX. Its implementation must
support Linux-specific arguments to {Get,Set}SockOpt.</p>
<p>All methods on this type are nonblocking; their exact behaviors match their Linux counterparts.</p>
<p><em>Warning:</em> This protocol is not yet ready for direct use by clients. Instead, clients should
use the BSD sockets API to interact with sockets. We plan to change this protocol substantially
and clients that couple directly to this protocol will make those changes more difficult.</p>


### AddIpMembership {#BaseSocket.AddIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_ADD_MEMBERSHIP</code></p>


#### Request {#BaseSocket.AddIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.AddIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpMembership_Result'>BaseSocket_AddIpMembership_Result</a></code>
            </td>
        </tr></table>

### AddIpv6Membership {#BaseSocket.AddIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_ADD_MEMBERSHIP</code>.</p>


#### Request {#BaseSocket.AddIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.AddIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpv6Membership_Result'>BaseSocket_AddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### Bind {#BaseSocket.Bind}

<p>Sets the local address used for the socket.</p>


#### Request {#BaseSocket.Bind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.Bind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Bind_Result'>BaseSocket_Bind_Result</a></code>
            </td>
        </tr></table>

### Clone {#BaseSocket.Clone}

<p>Create another connection to the same remote object.</p>
<p><code>flags</code> may be any of:</p>
<ul>
<li><code>OPEN_RIGHT_*</code></li>
<li><code>OPEN_FLAG_APPEND</code></li>
<li><code>OPEN_FLAG_NO_REMOTE</code></li>
<li><code>OPEN_FLAG_DESCRIBE</code></li>
<li><code>CLONE_FLAG_SAME_RIGHTS</code></li>
</ul>
<p>All other flags are ignored.</p>
<p>The <code>OPEN_RIGHT_*</code> bits in <code>flags</code> request corresponding rights over the resulting
cloned object.
The cloned object must have rights less than or equal to the original object, otherwise
returns <code>ZX_ERR_ACCESS_DENIED</code>.
Alternatively, pass <code>CLONE_FLAG_SAME_RIGHTS</code> to inherit the rights on the source connection.
It is invalid to pass any of the <code>OPEN_RIGHT_*</code> flags together with
<code>CLONE_FLAG_SAME_RIGHTS</code>.</p>


#### Request {#BaseSocket.Clone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### Close {#BaseSocket.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseSocket.Close_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Connect {#BaseSocket.Connect}

<p>Initiates a connection to a remote address.</p>


#### Request {#BaseSocket.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Connect_Result'>BaseSocket_Connect_Result</a></code>
            </td>
        </tr></table>

### Describe {#BaseSocket.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseSocket.Describe_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Disconnect {#BaseSocket.Disconnect}

<p>Clears connection information from this socket.</p>


#### Request {#BaseSocket.Disconnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.Disconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Disconnect_Result'>BaseSocket_Disconnect_Result</a></code>
            </td>
        </tr></table>

### DropIpMembership {#BaseSocket.DropIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_DROP_MEMBERSHIP</code></p>


#### Request {#BaseSocket.DropIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.DropIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpMembership_Result'>BaseSocket_DropIpMembership_Result</a></code>
            </td>
        </tr></table>

### DropIpv6Membership {#BaseSocket.DropIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_DROP_MEMBERSHIP</code>.</p>


#### Request {#BaseSocket.DropIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.DropIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpv6Membership_Result'>BaseSocket_DropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### GetAcceptConn {#BaseSocket.GetAcceptConn}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ACCEPTCONN</code>.</p>


#### Request {#BaseSocket.GetAcceptConn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetAcceptConn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetAcceptConn_Result'>BaseSocket_GetAcceptConn_Result</a></code>
            </td>
        </tr></table>

### GetAttr {#BaseSocket.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseSocket.GetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>

### GetBindToDevice {#BaseSocket.GetBindToDevice}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#BaseSocket.GetBindToDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetBindToDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBindToDevice_Result'>BaseSocket_GetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### GetBroadcast {#BaseSocket.GetBroadcast}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>


#### Request {#BaseSocket.GetBroadcast_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetBroadcast_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBroadcast_Result'>BaseSocket_GetBroadcast_Result</a></code>
            </td>
        </tr></table>

### GetError {#BaseSocket.GetError}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ERROR</code>.
Returns the last error if there is an error set on the socket.</p>


#### Request {#BaseSocket.GetError_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetError_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetError_Result'>BaseSocket_GetError_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastInterface {#BaseSocket.GetIpMulticastInterface}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>


#### Request {#BaseSocket.GetIpMulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastInterface_Result'>BaseSocket_GetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastLoopback {#BaseSocket.GetIpMulticastLoopback}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>


#### Request {#BaseSocket.GetIpMulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastLoopback_Result'>BaseSocket_GetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastTtl {#BaseSocket.GetIpMulticastTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>


#### Request {#BaseSocket.GetIpMulticastTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastTtl_Result'>BaseSocket_GetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpPacketInfo {#BaseSocket.GetIpPacketInfo}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>


#### Request {#BaseSocket.GetIpPacketInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpPacketInfo_Result'>BaseSocket_GetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpReceiveTypeOfService {#BaseSocket.GetIpReceiveTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>


#### Request {#BaseSocket.GetIpReceiveTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpReceiveTypeOfService_Result'>BaseSocket_GetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpTtl {#BaseSocket.GetIpTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>


#### Request {#BaseSocket.GetIpTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpTtl_Result'>BaseSocket_GetIpTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpTypeOfService {#BaseSocket.GetIpTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>


#### Request {#BaseSocket.GetIpTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpTypeOfService_Result'>BaseSocket_GetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastHops {#BaseSocket.GetIpv6MulticastHops}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>


#### Request {#BaseSocket.GetIpv6MulticastHops_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastHops_Result'>BaseSocket_GetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastInterface {#BaseSocket.GetIpv6MulticastInterface}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>


#### Request {#BaseSocket.GetIpv6MulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastInterface_Result'>BaseSocket_GetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastLoopback {#BaseSocket.GetIpv6MulticastLoopback}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>


#### Request {#BaseSocket.GetIpv6MulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastLoopback_Result'>BaseSocket_GetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpv6Only {#BaseSocket.GetIpv6Only}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>


#### Request {#BaseSocket.GetIpv6Only_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6Only_Result'>BaseSocket_GetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### GetIpv6ReceiveTrafficClass {#BaseSocket.GetIpv6ReceiveTrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>


#### Request {#BaseSocket.GetIpv6ReceiveTrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6ReceiveTrafficClass_Result'>BaseSocket_GetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetIpv6TrafficClass {#BaseSocket.GetIpv6TrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code>.</p>


#### Request {#BaseSocket.GetIpv6TrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6TrafficClass_Result'>BaseSocket_GetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetKeepAlive {#BaseSocket.GetKeepAlive}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>


#### Request {#BaseSocket.GetKeepAlive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetKeepAlive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetKeepAlive_Result'>BaseSocket_GetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### GetLinger {#BaseSocket.GetLinger}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>


#### Request {#BaseSocket.GetLinger_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetLinger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetLinger_Result'>BaseSocket_GetLinger_Result</a></code>
            </td>
        </tr></table>

### GetNoCheck {#BaseSocket.GetNoCheck}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>


#### Request {#BaseSocket.GetNoCheck_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetNoCheck_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetNoCheck_Result'>BaseSocket_GetNoCheck_Result</a></code>
            </td>
        </tr></table>

### GetOutOfBandInline {#BaseSocket.GetOutOfBandInline}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>


#### Request {#BaseSocket.GetOutOfBandInline_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetOutOfBandInline_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetOutOfBandInline_Result'>BaseSocket_GetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### GetPeerName {#BaseSocket.GetPeerName}

<p>Retrieves the remote socket address.</p>


#### Request {#BaseSocket.GetPeerName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetPeerName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetPeerName_Result'>BaseSocket_GetPeerName_Result</a></code>
            </td>
        </tr></table>

### GetReceiveBuffer {#BaseSocket.GetReceiveBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>


#### Request {#BaseSocket.GetReceiveBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetReceiveBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReceiveBuffer_Result'>BaseSocket_GetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### GetReuseAddress {#BaseSocket.GetReuseAddress}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>


#### Request {#BaseSocket.GetReuseAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetReuseAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReuseAddress_Result'>BaseSocket_GetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### GetReusePort {#BaseSocket.GetReusePort}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>


#### Request {#BaseSocket.GetReusePort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetReusePort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReusePort_Result'>BaseSocket_GetReusePort_Result</a></code>
            </td>
        </tr></table>

### GetSendBuffer {#BaseSocket.GetSendBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>


#### Request {#BaseSocket.GetSendBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetSendBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSendBuffer_Result'>BaseSocket_GetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### GetSockName {#BaseSocket.GetSockName}

<p>Retrieves the local socket address.</p>


#### Request {#BaseSocket.GetSockName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetSockName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSockName_Result'>BaseSocket_GetSockName_Result</a></code>
            </td>
        </tr></table>

### GetTimestamp {#BaseSocket.GetTimestamp}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>


#### Request {#BaseSocket.GetTimestamp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.GetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetTimestamp_Result'>BaseSocket_GetTimestamp_Result</a></code>
            </td>
        </tr></table>

### NodeGetFlags {#BaseSocket.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#BaseSocket.NodeGetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.NodeGetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### NodeSetFlags {#BaseSocket.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#BaseSocket.NodeSetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.NodeSetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnOpen {#BaseSocket.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>




#### Response {#BaseSocket.OnOpen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a>?</code>
            </td>
        </tr></table>

### SetAttr {#BaseSocket.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#BaseSocket.SetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBindToDevice {#BaseSocket.SetBindToDevice}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#BaseSocket.SetBindToDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetBindToDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBindToDevice_Result'>BaseSocket_SetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### SetBroadcast {#BaseSocket.SetBroadcast}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>


#### Request {#BaseSocket.SetBroadcast_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetBroadcast_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBroadcast_Result'>BaseSocket_SetBroadcast_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastInterface {#BaseSocket.SetIpMulticastInterface}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>


#### Request {#BaseSocket.SetIpMulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastInterface_Result'>BaseSocket_SetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastLoopback {#BaseSocket.SetIpMulticastLoopback}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>


#### Request {#BaseSocket.SetIpMulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastLoopback_Result'>BaseSocket_SetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastTtl {#BaseSocket.SetIpMulticastTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>


#### Request {#BaseSocket.SetIpMulticastTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastTtl_Result'>BaseSocket_SetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpPacketInfo {#BaseSocket.SetIpPacketInfo}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>


#### Request {#BaseSocket.SetIpPacketInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpPacketInfo_Result'>BaseSocket_SetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### SetIpReceiveTypeOfService {#BaseSocket.SetIpReceiveTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>


#### Request {#BaseSocket.SetIpReceiveTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpReceiveTypeOfService_Result'>BaseSocket_SetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpTtl {#BaseSocket.SetIpTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>


#### Request {#BaseSocket.SetIpTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTtl_Result'>BaseSocket_SetIpTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpTypeOfService {#BaseSocket.SetIpTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>


#### Request {#BaseSocket.SetIpTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTypeOfService_Result'>BaseSocket_SetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastHops {#BaseSocket.SetIpv6MulticastHops}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>


#### Request {#BaseSocket.SetIpv6MulticastHops_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastHops_Result'>BaseSocket_SetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastInterface {#BaseSocket.SetIpv6MulticastInterface}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>


#### Request {#BaseSocket.SetIpv6MulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastInterface_Result'>BaseSocket_SetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastLoopback {#BaseSocket.SetIpv6MulticastLoopback}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>


#### Request {#BaseSocket.SetIpv6MulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastLoopback_Result'>BaseSocket_SetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpv6Only {#BaseSocket.SetIpv6Only}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>


#### Request {#BaseSocket.SetIpv6Only_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6Only_Result'>BaseSocket_SetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### SetIpv6ReceiveTrafficClass {#BaseSocket.SetIpv6ReceiveTrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>


#### Request {#BaseSocket.SetIpv6ReceiveTrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6ReceiveTrafficClass_Result'>BaseSocket_SetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetIpv6TrafficClass {#BaseSocket.SetIpv6TrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code></p>


#### Request {#BaseSocket.SetIpv6TrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6TrafficClass_Result'>BaseSocket_SetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetKeepAlive {#BaseSocket.SetKeepAlive}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>


#### Request {#BaseSocket.SetKeepAlive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetKeepAlive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetKeepAlive_Result'>BaseSocket_SetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### SetLinger {#BaseSocket.SetLinger}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>


#### Request {#BaseSocket.SetLinger_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>linger</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>length_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetLinger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetLinger_Result'>BaseSocket_SetLinger_Result</a></code>
            </td>
        </tr></table>

### SetNoCheck {#BaseSocket.SetNoCheck}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>


#### Request {#BaseSocket.SetNoCheck_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetNoCheck_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetNoCheck_Result'>BaseSocket_SetNoCheck_Result</a></code>
            </td>
        </tr></table>

### SetOutOfBandInline {#BaseSocket.SetOutOfBandInline}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>


#### Request {#BaseSocket.SetOutOfBandInline_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetOutOfBandInline_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetOutOfBandInline_Result'>BaseSocket_SetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### SetReceiveBuffer {#BaseSocket.SetReceiveBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>


#### Request {#BaseSocket.SetReceiveBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetReceiveBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReceiveBuffer_Result'>BaseSocket_SetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### SetReuseAddress {#BaseSocket.SetReuseAddress}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>


#### Request {#BaseSocket.SetReuseAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetReuseAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReuseAddress_Result'>BaseSocket_SetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### SetReusePort {#BaseSocket.SetReusePort}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>


#### Request {#BaseSocket.SetReusePort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetReusePort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReusePort_Result'>BaseSocket_SetReusePort_Result</a></code>
            </td>
        </tr></table>

### SetSendBuffer {#BaseSocket.SetSendBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>


#### Request {#BaseSocket.SetSendBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetSendBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSendBuffer_Result'>BaseSocket_SetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### SetTimestamp {#BaseSocket.SetTimestamp}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>


#### Request {#BaseSocket.SetTimestamp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseSocket.SetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetTimestamp_Result'>BaseSocket_SetTimestamp_Result</a></code>
            </td>
        </tr></table>

### Shutdown {#BaseSocket.Shutdown}

<p>Shuts down part of the socket.</p>


#### Request {#BaseSocket.Shutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.Shutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Shutdown_Result'>BaseSocket_Shutdown_Result</a></code>
            </td>
        </tr></table>

### Shutdown2 {#BaseSocket.Shutdown2}

<p><b>DEPRECATED </b>- Use Shutdown instead</p>

#### Request {#BaseSocket.Shutdown2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.Shutdown2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Shutdown2_Result'>BaseSocket_Shutdown2_Result</a></code>
            </td>
        </tr></table>

### Sync {#BaseSocket.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseSocket.Sync_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BaseSocket.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## DatagramSocket {#DatagramSocket}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=388)*

<p>A datagram socket.</p>
<p>This type's <a class='link' href='../fuchsia.io.Node/'>fuchsia.io.Node</a>/<a class='link' href='../fuchsia.io.Node/#Describe'>Describe</a> method returns an eventpair which is used to signal
additional information about the state of the socket such as readiness or shutdown-ness.</p>
<p>All methods on this type are nonblocking; their exact behaviors match their Linux counterparts.</p>


### AddIpMembership {#DatagramSocket.AddIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_ADD_MEMBERSHIP</code></p>


#### Request {#DatagramSocket.AddIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.AddIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpMembership_Result'>BaseSocket_AddIpMembership_Result</a></code>
            </td>
        </tr></table>

### AddIpv6Membership {#DatagramSocket.AddIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_ADD_MEMBERSHIP</code>.</p>


#### Request {#DatagramSocket.AddIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.AddIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpv6Membership_Result'>BaseSocket_AddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### Bind {#DatagramSocket.Bind}

<p>Sets the local address used for the socket.</p>


#### Request {#DatagramSocket.Bind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.Bind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Bind_Result'>BaseSocket_Bind_Result</a></code>
            </td>
        </tr></table>

### Clone {#DatagramSocket.Clone}

<p>Create another connection to the same remote object.</p>
<p><code>flags</code> may be any of:</p>
<ul>
<li><code>OPEN_RIGHT_*</code></li>
<li><code>OPEN_FLAG_APPEND</code></li>
<li><code>OPEN_FLAG_NO_REMOTE</code></li>
<li><code>OPEN_FLAG_DESCRIBE</code></li>
<li><code>CLONE_FLAG_SAME_RIGHTS</code></li>
</ul>
<p>All other flags are ignored.</p>
<p>The <code>OPEN_RIGHT_*</code> bits in <code>flags</code> request corresponding rights over the resulting
cloned object.
The cloned object must have rights less than or equal to the original object, otherwise
returns <code>ZX_ERR_ACCESS_DENIED</code>.
Alternatively, pass <code>CLONE_FLAG_SAME_RIGHTS</code> to inherit the rights on the source connection.
It is invalid to pass any of the <code>OPEN_RIGHT_*</code> flags together with
<code>CLONE_FLAG_SAME_RIGHTS</code>.</p>


#### Request {#DatagramSocket.Clone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### Close {#DatagramSocket.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#DatagramSocket.Close_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Connect {#DatagramSocket.Connect}

<p>Initiates a connection to a remote address.</p>


#### Request {#DatagramSocket.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Connect_Result'>BaseSocket_Connect_Result</a></code>
            </td>
        </tr></table>

### Describe {#DatagramSocket.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#DatagramSocket.Describe_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Disconnect {#DatagramSocket.Disconnect}

<p>Clears connection information from this socket.</p>


#### Request {#DatagramSocket.Disconnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.Disconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Disconnect_Result'>BaseSocket_Disconnect_Result</a></code>
            </td>
        </tr></table>

### DropIpMembership {#DatagramSocket.DropIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_DROP_MEMBERSHIP</code></p>


#### Request {#DatagramSocket.DropIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.DropIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpMembership_Result'>BaseSocket_DropIpMembership_Result</a></code>
            </td>
        </tr></table>

### DropIpv6Membership {#DatagramSocket.DropIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_DROP_MEMBERSHIP</code>.</p>


#### Request {#DatagramSocket.DropIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.DropIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpv6Membership_Result'>BaseSocket_DropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### GetAcceptConn {#DatagramSocket.GetAcceptConn}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ACCEPTCONN</code>.</p>


#### Request {#DatagramSocket.GetAcceptConn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetAcceptConn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetAcceptConn_Result'>BaseSocket_GetAcceptConn_Result</a></code>
            </td>
        </tr></table>

### GetAttr {#DatagramSocket.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>


#### Request {#DatagramSocket.GetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>

### GetBindToDevice {#DatagramSocket.GetBindToDevice}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#DatagramSocket.GetBindToDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetBindToDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBindToDevice_Result'>BaseSocket_GetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### GetBroadcast {#DatagramSocket.GetBroadcast}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>


#### Request {#DatagramSocket.GetBroadcast_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetBroadcast_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBroadcast_Result'>BaseSocket_GetBroadcast_Result</a></code>
            </td>
        </tr></table>

### GetError {#DatagramSocket.GetError}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ERROR</code>.
Returns the last error if there is an error set on the socket.</p>


#### Request {#DatagramSocket.GetError_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetError_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetError_Result'>BaseSocket_GetError_Result</a></code>
            </td>
        </tr></table>

### GetInfo {#DatagramSocket.GetInfo}

<p>Retrieves creation information from the socket.</p>
<ul>
<li>response <code>domain</code> the socket's associated domain.</li>
<li>response <code>proto</code> the socket's associated protocol.</li>
</ul>


#### Request {#DatagramSocket.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_GetInfo_Result'>DatagramSocket_GetInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastInterface {#DatagramSocket.GetIpMulticastInterface}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>


#### Request {#DatagramSocket.GetIpMulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastInterface_Result'>BaseSocket_GetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastLoopback {#DatagramSocket.GetIpMulticastLoopback}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>


#### Request {#DatagramSocket.GetIpMulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastLoopback_Result'>BaseSocket_GetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastTtl {#DatagramSocket.GetIpMulticastTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>


#### Request {#DatagramSocket.GetIpMulticastTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastTtl_Result'>BaseSocket_GetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpPacketInfo {#DatagramSocket.GetIpPacketInfo}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>


#### Request {#DatagramSocket.GetIpPacketInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpPacketInfo_Result'>BaseSocket_GetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpReceiveTypeOfService {#DatagramSocket.GetIpReceiveTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>


#### Request {#DatagramSocket.GetIpReceiveTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpReceiveTypeOfService_Result'>BaseSocket_GetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpTtl {#DatagramSocket.GetIpTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>


#### Request {#DatagramSocket.GetIpTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpTtl_Result'>BaseSocket_GetIpTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpTypeOfService {#DatagramSocket.GetIpTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>


#### Request {#DatagramSocket.GetIpTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpTypeOfService_Result'>BaseSocket_GetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastHops {#DatagramSocket.GetIpv6MulticastHops}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>


#### Request {#DatagramSocket.GetIpv6MulticastHops_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastHops_Result'>BaseSocket_GetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastInterface {#DatagramSocket.GetIpv6MulticastInterface}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>


#### Request {#DatagramSocket.GetIpv6MulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastInterface_Result'>BaseSocket_GetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastLoopback {#DatagramSocket.GetIpv6MulticastLoopback}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>


#### Request {#DatagramSocket.GetIpv6MulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastLoopback_Result'>BaseSocket_GetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpv6Only {#DatagramSocket.GetIpv6Only}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>


#### Request {#DatagramSocket.GetIpv6Only_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6Only_Result'>BaseSocket_GetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### GetIpv6ReceiveTrafficClass {#DatagramSocket.GetIpv6ReceiveTrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>


#### Request {#DatagramSocket.GetIpv6ReceiveTrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6ReceiveTrafficClass_Result'>BaseSocket_GetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetIpv6TrafficClass {#DatagramSocket.GetIpv6TrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code>.</p>


#### Request {#DatagramSocket.GetIpv6TrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6TrafficClass_Result'>BaseSocket_GetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetKeepAlive {#DatagramSocket.GetKeepAlive}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>


#### Request {#DatagramSocket.GetKeepAlive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetKeepAlive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetKeepAlive_Result'>BaseSocket_GetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### GetLinger {#DatagramSocket.GetLinger}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>


#### Request {#DatagramSocket.GetLinger_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetLinger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetLinger_Result'>BaseSocket_GetLinger_Result</a></code>
            </td>
        </tr></table>

### GetNoCheck {#DatagramSocket.GetNoCheck}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>


#### Request {#DatagramSocket.GetNoCheck_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetNoCheck_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetNoCheck_Result'>BaseSocket_GetNoCheck_Result</a></code>
            </td>
        </tr></table>

### GetOutOfBandInline {#DatagramSocket.GetOutOfBandInline}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>


#### Request {#DatagramSocket.GetOutOfBandInline_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetOutOfBandInline_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetOutOfBandInline_Result'>BaseSocket_GetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### GetPeerName {#DatagramSocket.GetPeerName}

<p>Retrieves the remote socket address.</p>


#### Request {#DatagramSocket.GetPeerName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetPeerName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetPeerName_Result'>BaseSocket_GetPeerName_Result</a></code>
            </td>
        </tr></table>

### GetReceiveBuffer {#DatagramSocket.GetReceiveBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>


#### Request {#DatagramSocket.GetReceiveBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetReceiveBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReceiveBuffer_Result'>BaseSocket_GetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### GetReuseAddress {#DatagramSocket.GetReuseAddress}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>


#### Request {#DatagramSocket.GetReuseAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetReuseAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReuseAddress_Result'>BaseSocket_GetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### GetReusePort {#DatagramSocket.GetReusePort}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>


#### Request {#DatagramSocket.GetReusePort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetReusePort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReusePort_Result'>BaseSocket_GetReusePort_Result</a></code>
            </td>
        </tr></table>

### GetSendBuffer {#DatagramSocket.GetSendBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>


#### Request {#DatagramSocket.GetSendBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetSendBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSendBuffer_Result'>BaseSocket_GetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### GetSockName {#DatagramSocket.GetSockName}

<p>Retrieves the local socket address.</p>


#### Request {#DatagramSocket.GetSockName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetSockName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSockName_Result'>BaseSocket_GetSockName_Result</a></code>
            </td>
        </tr></table>

### GetTimestamp {#DatagramSocket.GetTimestamp}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>


#### Request {#DatagramSocket.GetTimestamp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.GetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetTimestamp_Result'>BaseSocket_GetTimestamp_Result</a></code>
            </td>
        </tr></table>

### NodeGetFlags {#DatagramSocket.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#DatagramSocket.NodeGetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.NodeGetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### NodeSetFlags {#DatagramSocket.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#DatagramSocket.NodeSetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.NodeSetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnOpen {#DatagramSocket.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>




#### Response {#DatagramSocket.OnOpen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a>?</code>
            </td>
        </tr></table>

### RecvMsg {#DatagramSocket.RecvMsg}

<p>Receives a message from the socket.</p>
<ul>
<li>request <code>want_addr</code> request message's source address information to be
returned.</li>
<li>request <code>data_len</code> the maximum allowed length of the response data
buffer.</li>
<li>request <code>want_control</code> request ancillary data to be returned.</li>
<li>request <code>flags</code> flags for the receive request.</li>
</ul>
<ul>
<li>response <code>addr</code> the message's source address information, if requested.</li>
<li>response <code>data</code> the message.</li>
<li>response <code>control</code> control messages, if requested.</li>
<li>response <code>truncated</code> indicates whether or not the returned message was
truncated.</li>
</ul>


#### Request {#DatagramSocket.RecvMsg_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>want_addr</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>data_len</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>want_control</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#RecvMsgFlags'>RecvMsgFlags</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.RecvMsg_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_RecvMsg_Result'>DatagramSocket_RecvMsg_Result</a></code>
            </td>
        </tr></table>

### SendMsg {#DatagramSocket.SendMsg}

<p>Sends a message on the socket.</p>
<ul>
<li>request <code>addr</code> the address to send the message to. If unset, will send
to the connected peer.</li>
<li>request <code>data</code> the message.</li>
<li>request <code>control</code> ancillary data.</li>
<li>request <code>flags</code> flags for the send request.</li>
</ul>
<ul>
<li>response <code>len</code> the number of bytes sent.</li>
</ul>


#### Request {#DatagramSocket.SendMsg_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a>?</code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>control</code></td>
            <td>
                <code><a class='link' href='#SendControlData'>SendControlData</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#SendMsgFlags'>SendMsgFlags</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SendMsg_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_SendMsg_Result'>DatagramSocket_SendMsg_Result</a></code>
            </td>
        </tr></table>

### SetAttr {#DatagramSocket.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#DatagramSocket.SetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBindToDevice {#DatagramSocket.SetBindToDevice}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#DatagramSocket.SetBindToDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetBindToDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBindToDevice_Result'>BaseSocket_SetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### SetBroadcast {#DatagramSocket.SetBroadcast}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>


#### Request {#DatagramSocket.SetBroadcast_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetBroadcast_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBroadcast_Result'>BaseSocket_SetBroadcast_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastInterface {#DatagramSocket.SetIpMulticastInterface}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>


#### Request {#DatagramSocket.SetIpMulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastInterface_Result'>BaseSocket_SetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastLoopback {#DatagramSocket.SetIpMulticastLoopback}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>


#### Request {#DatagramSocket.SetIpMulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastLoopback_Result'>BaseSocket_SetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastTtl {#DatagramSocket.SetIpMulticastTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>


#### Request {#DatagramSocket.SetIpMulticastTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastTtl_Result'>BaseSocket_SetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpPacketInfo {#DatagramSocket.SetIpPacketInfo}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>


#### Request {#DatagramSocket.SetIpPacketInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpPacketInfo_Result'>BaseSocket_SetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### SetIpReceiveTypeOfService {#DatagramSocket.SetIpReceiveTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>


#### Request {#DatagramSocket.SetIpReceiveTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpReceiveTypeOfService_Result'>BaseSocket_SetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpTtl {#DatagramSocket.SetIpTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>


#### Request {#DatagramSocket.SetIpTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTtl_Result'>BaseSocket_SetIpTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpTypeOfService {#DatagramSocket.SetIpTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>


#### Request {#DatagramSocket.SetIpTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTypeOfService_Result'>BaseSocket_SetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastHops {#DatagramSocket.SetIpv6MulticastHops}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>


#### Request {#DatagramSocket.SetIpv6MulticastHops_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastHops_Result'>BaseSocket_SetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastInterface {#DatagramSocket.SetIpv6MulticastInterface}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>


#### Request {#DatagramSocket.SetIpv6MulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastInterface_Result'>BaseSocket_SetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastLoopback {#DatagramSocket.SetIpv6MulticastLoopback}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>


#### Request {#DatagramSocket.SetIpv6MulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastLoopback_Result'>BaseSocket_SetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpv6Only {#DatagramSocket.SetIpv6Only}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>


#### Request {#DatagramSocket.SetIpv6Only_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6Only_Result'>BaseSocket_SetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### SetIpv6ReceiveTrafficClass {#DatagramSocket.SetIpv6ReceiveTrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>


#### Request {#DatagramSocket.SetIpv6ReceiveTrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6ReceiveTrafficClass_Result'>BaseSocket_SetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetIpv6TrafficClass {#DatagramSocket.SetIpv6TrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code></p>


#### Request {#DatagramSocket.SetIpv6TrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6TrafficClass_Result'>BaseSocket_SetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetKeepAlive {#DatagramSocket.SetKeepAlive}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>


#### Request {#DatagramSocket.SetKeepAlive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetKeepAlive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetKeepAlive_Result'>BaseSocket_SetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### SetLinger {#DatagramSocket.SetLinger}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>


#### Request {#DatagramSocket.SetLinger_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>linger</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>length_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetLinger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetLinger_Result'>BaseSocket_SetLinger_Result</a></code>
            </td>
        </tr></table>

### SetNoCheck {#DatagramSocket.SetNoCheck}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>


#### Request {#DatagramSocket.SetNoCheck_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetNoCheck_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetNoCheck_Result'>BaseSocket_SetNoCheck_Result</a></code>
            </td>
        </tr></table>

### SetOutOfBandInline {#DatagramSocket.SetOutOfBandInline}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>


#### Request {#DatagramSocket.SetOutOfBandInline_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetOutOfBandInline_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetOutOfBandInline_Result'>BaseSocket_SetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### SetReceiveBuffer {#DatagramSocket.SetReceiveBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>


#### Request {#DatagramSocket.SetReceiveBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetReceiveBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReceiveBuffer_Result'>BaseSocket_SetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### SetReuseAddress {#DatagramSocket.SetReuseAddress}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>


#### Request {#DatagramSocket.SetReuseAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetReuseAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReuseAddress_Result'>BaseSocket_SetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### SetReusePort {#DatagramSocket.SetReusePort}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>


#### Request {#DatagramSocket.SetReusePort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetReusePort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReusePort_Result'>BaseSocket_SetReusePort_Result</a></code>
            </td>
        </tr></table>

### SetSendBuffer {#DatagramSocket.SetSendBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>


#### Request {#DatagramSocket.SetSendBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetSendBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSendBuffer_Result'>BaseSocket_SetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### SetTimestamp {#DatagramSocket.SetTimestamp}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>


#### Request {#DatagramSocket.SetTimestamp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.SetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetTimestamp_Result'>BaseSocket_SetTimestamp_Result</a></code>
            </td>
        </tr></table>

### Shutdown {#DatagramSocket.Shutdown}

<p>Shuts down part of the socket.</p>


#### Request {#DatagramSocket.Shutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.Shutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Shutdown_Result'>BaseSocket_Shutdown_Result</a></code>
            </td>
        </tr></table>

### Shutdown2 {#DatagramSocket.Shutdown2}

<p><b>DEPRECATED </b>- Use Shutdown instead</p>

#### Request {#DatagramSocket.Shutdown2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.Shutdown2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Shutdown2_Result'>BaseSocket_Shutdown2_Result</a></code>
            </td>
        </tr></table>

### Sync {#DatagramSocket.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#DatagramSocket.Sync_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DatagramSocket.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Provider {#Provider}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=778)*

<p>Provider implements the POSIX sockets API.</p>


### DatagramSocket {#Provider.DatagramSocket}

<p>Requests a datagram socket with the specified parameters.</p>


#### Request {#Provider.DatagramSocket_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='#Domain'>Domain</a></code>
            </td>
        </tr><tr>
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketProtocol'>DatagramSocketProtocol</a></code>
            </td>
        </tr></table>


#### Response {#Provider.DatagramSocket_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Provider_DatagramSocket_Result'>Provider_DatagramSocket_Result</a></code>
            </td>
        </tr></table>

### GetInterfaceAddresses {#Provider.GetInterfaceAddresses}

<p>Requests a list of <a class='link' href='#fuchsia.posix.socket.InterfaceAddresses'>fuchsia.posix.socket.InterfaceAddresses</a>
describing the network interfaces on the system.</p>


#### Request {#Provider.GetInterfaceAddresses_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Provider.GetInterfaceAddresses_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interfaces</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InterfaceAddresses'>InterfaceAddresses</a>&gt;</code>
            </td>
        </tr></table>

### InterfaceIndexToName {#Provider.InterfaceIndexToName}

<p>Looks up an interface by its index and returns its name. Returns <code>ZX_ERR_NOT_FOUND</code> if the
specified index doesn't exist.</p>


#### Request {#Provider.InterfaceIndexToName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Provider.InterfaceIndexToName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceIndexToName_Result'>Provider_InterfaceIndexToName_Result</a></code>
            </td>
        </tr></table>

### InterfaceNameToFlags {#Provider.InterfaceNameToFlags}

<p>Looks up an interface by its name and returns its flags. Returns <code>ZX_ERR_NOT_FOUND</code> if the
specified name doesn't exist.</p>


#### Request {#Provider.InterfaceNameToFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
        </tr></table>


#### Response {#Provider.InterfaceNameToFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceNameToFlags_Result'>Provider_InterfaceNameToFlags_Result</a></code>
            </td>
        </tr></table>

### InterfaceNameToIndex {#Provider.InterfaceNameToIndex}

<p>Looks up an interface by its name and returns its index. Returns <code>ZX_ERR_NOT_FOUND</code> if the
specified name doesn't exist.</p>


#### Request {#Provider.InterfaceNameToIndex_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
        </tr></table>


#### Response {#Provider.InterfaceNameToIndex_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceNameToIndex_Result'>Provider_InterfaceNameToIndex_Result</a></code>
            </td>
        </tr></table>

### StreamSocket {#Provider.StreamSocket}

<p>Requests a stream socket with the specified parameters.</p>


#### Request {#Provider.StreamSocket_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='#Domain'>Domain</a></code>
            </td>
        </tr><tr>
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#StreamSocketProtocol'>StreamSocketProtocol</a></code>
            </td>
        </tr></table>


#### Response {#Provider.StreamSocket_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Provider_StreamSocket_Result'>Provider_StreamSocket_Result</a></code>
            </td>
        </tr></table>

## StreamSocket {#StreamSocket}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=452)*

<p>A stream socket.</p>
<p>This type's <a class='link' href='../fuchsia.io.Node/'>fuchsia.io.Node</a>/<a class='link' href='../fuchsia.io.Node/#Describe'>Describe</a> method returns a socket which is used to transfer data
to and from the caller. Signals are used to communicate additional information about the state
of the socket such as connectedness and the presence of incoming connections in the case of a
listening socket.</p>
<p>All methods on this type are nonblocking; their exact behaviors match their Linux counterparts.</p>


### Accept {#StreamSocket.Accept}

<p>Accepts a buffered incoming connection.</p>


#### Request {#StreamSocket.Accept_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>want_addr</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.Accept_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_Accept_Result'>StreamSocket_Accept_Result</a></code>
            </td>
        </tr></table>

### AddIpMembership {#StreamSocket.AddIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_ADD_MEMBERSHIP</code></p>


#### Request {#StreamSocket.AddIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.AddIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpMembership_Result'>BaseSocket_AddIpMembership_Result</a></code>
            </td>
        </tr></table>

### AddIpv6Membership {#StreamSocket.AddIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_ADD_MEMBERSHIP</code>.</p>


#### Request {#StreamSocket.AddIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.AddIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpv6Membership_Result'>BaseSocket_AddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### Bind {#StreamSocket.Bind}

<p>Sets the local address used for the socket.</p>


#### Request {#StreamSocket.Bind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.Bind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Bind_Result'>BaseSocket_Bind_Result</a></code>
            </td>
        </tr></table>

### Clone {#StreamSocket.Clone}

<p>Create another connection to the same remote object.</p>
<p><code>flags</code> may be any of:</p>
<ul>
<li><code>OPEN_RIGHT_*</code></li>
<li><code>OPEN_FLAG_APPEND</code></li>
<li><code>OPEN_FLAG_NO_REMOTE</code></li>
<li><code>OPEN_FLAG_DESCRIBE</code></li>
<li><code>CLONE_FLAG_SAME_RIGHTS</code></li>
</ul>
<p>All other flags are ignored.</p>
<p>The <code>OPEN_RIGHT_*</code> bits in <code>flags</code> request corresponding rights over the resulting
cloned object.
The cloned object must have rights less than or equal to the original object, otherwise
returns <code>ZX_ERR_ACCESS_DENIED</code>.
Alternatively, pass <code>CLONE_FLAG_SAME_RIGHTS</code> to inherit the rights on the source connection.
It is invalid to pass any of the <code>OPEN_RIGHT_*</code> flags together with
<code>CLONE_FLAG_SAME_RIGHTS</code>.</p>


#### Request {#StreamSocket.Clone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### Close {#StreamSocket.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#StreamSocket.Close_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Connect {#StreamSocket.Connect}

<p>Initiates a connection to a remote address.</p>


#### Request {#StreamSocket.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Connect_Result'>BaseSocket_Connect_Result</a></code>
            </td>
        </tr></table>

### Describe {#StreamSocket.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#StreamSocket.Describe_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Disconnect {#StreamSocket.Disconnect}

<p>Clears connection information from this socket.</p>


#### Request {#StreamSocket.Disconnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.Disconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Disconnect_Result'>BaseSocket_Disconnect_Result</a></code>
            </td>
        </tr></table>

### DropIpMembership {#StreamSocket.DropIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_DROP_MEMBERSHIP</code></p>


#### Request {#StreamSocket.DropIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.DropIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpMembership_Result'>BaseSocket_DropIpMembership_Result</a></code>
            </td>
        </tr></table>

### DropIpv6Membership {#StreamSocket.DropIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_DROP_MEMBERSHIP</code>.</p>


#### Request {#StreamSocket.DropIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.DropIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpv6Membership_Result'>BaseSocket_DropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### GetAcceptConn {#StreamSocket.GetAcceptConn}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ACCEPTCONN</code>.</p>


#### Request {#StreamSocket.GetAcceptConn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetAcceptConn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetAcceptConn_Result'>BaseSocket_GetAcceptConn_Result</a></code>
            </td>
        </tr></table>

### GetAttr {#StreamSocket.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>


#### Request {#StreamSocket.GetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>

### GetBindToDevice {#StreamSocket.GetBindToDevice}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#StreamSocket.GetBindToDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetBindToDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBindToDevice_Result'>BaseSocket_GetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### GetBroadcast {#StreamSocket.GetBroadcast}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>


#### Request {#StreamSocket.GetBroadcast_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetBroadcast_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBroadcast_Result'>BaseSocket_GetBroadcast_Result</a></code>
            </td>
        </tr></table>

### GetError {#StreamSocket.GetError}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ERROR</code>.
Returns the last error if there is an error set on the socket.</p>


#### Request {#StreamSocket.GetError_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetError_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetError_Result'>BaseSocket_GetError_Result</a></code>
            </td>
        </tr></table>

### GetInfo {#StreamSocket.GetInfo}

<p>Retrieves creation information from the socket.</p>


#### Request {#StreamSocket.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetInfo_Result'>StreamSocket_GetInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastInterface {#StreamSocket.GetIpMulticastInterface}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>


#### Request {#StreamSocket.GetIpMulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastInterface_Result'>BaseSocket_GetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastLoopback {#StreamSocket.GetIpMulticastLoopback}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>


#### Request {#StreamSocket.GetIpMulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastLoopback_Result'>BaseSocket_GetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastTtl {#StreamSocket.GetIpMulticastTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>


#### Request {#StreamSocket.GetIpMulticastTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastTtl_Result'>BaseSocket_GetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpPacketInfo {#StreamSocket.GetIpPacketInfo}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>


#### Request {#StreamSocket.GetIpPacketInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpPacketInfo_Result'>BaseSocket_GetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpReceiveTypeOfService {#StreamSocket.GetIpReceiveTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>


#### Request {#StreamSocket.GetIpReceiveTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpReceiveTypeOfService_Result'>BaseSocket_GetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpTtl {#StreamSocket.GetIpTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>


#### Request {#StreamSocket.GetIpTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpTtl_Result'>BaseSocket_GetIpTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpTypeOfService {#StreamSocket.GetIpTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>


#### Request {#StreamSocket.GetIpTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpTypeOfService_Result'>BaseSocket_GetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastHops {#StreamSocket.GetIpv6MulticastHops}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>


#### Request {#StreamSocket.GetIpv6MulticastHops_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastHops_Result'>BaseSocket_GetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastInterface {#StreamSocket.GetIpv6MulticastInterface}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>


#### Request {#StreamSocket.GetIpv6MulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastInterface_Result'>BaseSocket_GetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastLoopback {#StreamSocket.GetIpv6MulticastLoopback}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>


#### Request {#StreamSocket.GetIpv6MulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastLoopback_Result'>BaseSocket_GetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpv6Only {#StreamSocket.GetIpv6Only}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>


#### Request {#StreamSocket.GetIpv6Only_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6Only_Result'>BaseSocket_GetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### GetIpv6ReceiveTrafficClass {#StreamSocket.GetIpv6ReceiveTrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>


#### Request {#StreamSocket.GetIpv6ReceiveTrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6ReceiveTrafficClass_Result'>BaseSocket_GetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetIpv6TrafficClass {#StreamSocket.GetIpv6TrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code>.</p>


#### Request {#StreamSocket.GetIpv6TrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6TrafficClass_Result'>BaseSocket_GetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetKeepAlive {#StreamSocket.GetKeepAlive}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>


#### Request {#StreamSocket.GetKeepAlive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetKeepAlive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetKeepAlive_Result'>BaseSocket_GetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### GetLinger {#StreamSocket.GetLinger}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>


#### Request {#StreamSocket.GetLinger_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetLinger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetLinger_Result'>BaseSocket_GetLinger_Result</a></code>
            </td>
        </tr></table>

### GetNoCheck {#StreamSocket.GetNoCheck}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>


#### Request {#StreamSocket.GetNoCheck_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetNoCheck_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetNoCheck_Result'>BaseSocket_GetNoCheck_Result</a></code>
            </td>
        </tr></table>

### GetOutOfBandInline {#StreamSocket.GetOutOfBandInline}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>


#### Request {#StreamSocket.GetOutOfBandInline_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetOutOfBandInline_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetOutOfBandInline_Result'>BaseSocket_GetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### GetPeerName {#StreamSocket.GetPeerName}

<p>Retrieves the remote socket address.</p>


#### Request {#StreamSocket.GetPeerName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetPeerName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetPeerName_Result'>BaseSocket_GetPeerName_Result</a></code>
            </td>
        </tr></table>

### GetReceiveBuffer {#StreamSocket.GetReceiveBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>


#### Request {#StreamSocket.GetReceiveBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetReceiveBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReceiveBuffer_Result'>BaseSocket_GetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### GetReuseAddress {#StreamSocket.GetReuseAddress}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>


#### Request {#StreamSocket.GetReuseAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetReuseAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReuseAddress_Result'>BaseSocket_GetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### GetReusePort {#StreamSocket.GetReusePort}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>


#### Request {#StreamSocket.GetReusePort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetReusePort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReusePort_Result'>BaseSocket_GetReusePort_Result</a></code>
            </td>
        </tr></table>

### GetSendBuffer {#StreamSocket.GetSendBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>


#### Request {#StreamSocket.GetSendBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetSendBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSendBuffer_Result'>BaseSocket_GetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### GetSockName {#StreamSocket.GetSockName}

<p>Retrieves the local socket address.</p>


#### Request {#StreamSocket.GetSockName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetSockName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSockName_Result'>BaseSocket_GetSockName_Result</a></code>
            </td>
        </tr></table>

### GetTcpCongestion {#StreamSocket.GetTcpCongestion}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_CONGESTION</code>.</p>


#### Request {#StreamSocket.GetTcpCongestion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpCongestion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpCongestion_Result'>StreamSocket_GetTcpCongestion_Result</a></code>
            </td>
        </tr></table>

### GetTcpCork {#StreamSocket.GetTcpCork}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_CORK</code>.</p>


#### Request {#StreamSocket.GetTcpCork_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpCork_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpCork_Result'>StreamSocket_GetTcpCork_Result</a></code>
            </td>
        </tr></table>

### GetTcpDeferAccept {#StreamSocket.GetTcpDeferAccept}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_DEFER_ACCEPT</code>.</p>


#### Request {#StreamSocket.GetTcpDeferAccept_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpDeferAccept_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpDeferAccept_Result'>StreamSocket_GetTcpDeferAccept_Result</a></code>
            </td>
        </tr></table>

### GetTcpInfo {#StreamSocket.GetTcpInfo}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_INFO</code>.</p>


#### Request {#StreamSocket.GetTcpInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpInfo_Result'>StreamSocket_GetTcpInfo_Result</a></code>
            </td>
        </tr></table>

### GetTcpKeepAliveCount {#StreamSocket.GetTcpKeepAliveCount}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_KEEPCNT</code>.</p>


#### Request {#StreamSocket.GetTcpKeepAliveCount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpKeepAliveCount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveCount_Result'>StreamSocket_GetTcpKeepAliveCount_Result</a></code>
            </td>
        </tr></table>

### GetTcpKeepAliveIdle {#StreamSocket.GetTcpKeepAliveIdle}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_KEEPIDLE</code>.</p>


#### Request {#StreamSocket.GetTcpKeepAliveIdle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpKeepAliveIdle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveIdle_Result'>StreamSocket_GetTcpKeepAliveIdle_Result</a></code>
            </td>
        </tr></table>

### GetTcpKeepAliveInterval {#StreamSocket.GetTcpKeepAliveInterval}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_KEEPINTVL</code>.</p>


#### Request {#StreamSocket.GetTcpKeepAliveInterval_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpKeepAliveInterval_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveInterval_Result'>StreamSocket_GetTcpKeepAliveInterval_Result</a></code>
            </td>
        </tr></table>

### GetTcpLinger {#StreamSocket.GetTcpLinger}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_LINGER2</code>.</p>


#### Request {#StreamSocket.GetTcpLinger_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpLinger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpLinger_Result'>StreamSocket_GetTcpLinger_Result</a></code>
            </td>
        </tr></table>

### GetTcpMaxSegment {#StreamSocket.GetTcpMaxSegment}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_MAXSEG</code>.</p>


#### Request {#StreamSocket.GetTcpMaxSegment_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpMaxSegment_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpMaxSegment_Result'>StreamSocket_GetTcpMaxSegment_Result</a></code>
            </td>
        </tr></table>

### GetTcpNoDelay {#StreamSocket.GetTcpNoDelay}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_NODELAY</code>.</p>


#### Request {#StreamSocket.GetTcpNoDelay_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpNoDelay_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpNoDelay_Result'>StreamSocket_GetTcpNoDelay_Result</a></code>
            </td>
        </tr></table>

### GetTcpQuickAck {#StreamSocket.GetTcpQuickAck}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_QUICKACK</code>.</p>


#### Request {#StreamSocket.GetTcpQuickAck_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpQuickAck_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpQuickAck_Result'>StreamSocket_GetTcpQuickAck_Result</a></code>
            </td>
        </tr></table>

### GetTcpSynCount {#StreamSocket.GetTcpSynCount}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_SYNCNT</code>.</p>


#### Request {#StreamSocket.GetTcpSynCount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpSynCount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpSynCount_Result'>StreamSocket_GetTcpSynCount_Result</a></code>
            </td>
        </tr></table>

### GetTcpUserTimeout {#StreamSocket.GetTcpUserTimeout}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_USER_TIMEOUT</code>.</p>


#### Request {#StreamSocket.GetTcpUserTimeout_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpUserTimeout_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpUserTimeout_Result'>StreamSocket_GetTcpUserTimeout_Result</a></code>
            </td>
        </tr></table>

### GetTcpWindowClamp {#StreamSocket.GetTcpWindowClamp}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_WINDOW_CLAMP</code>.</p>


#### Request {#StreamSocket.GetTcpWindowClamp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTcpWindowClamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpWindowClamp_Result'>StreamSocket_GetTcpWindowClamp_Result</a></code>
            </td>
        </tr></table>

### GetTimestamp {#StreamSocket.GetTimestamp}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>


#### Request {#StreamSocket.GetTimestamp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.GetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetTimestamp_Result'>BaseSocket_GetTimestamp_Result</a></code>
            </td>
        </tr></table>

### Listen {#StreamSocket.Listen}

<p>Begins listening for new incoming connections. At most <code>backlog</code> connections will be
buffered.</p>


#### Request {#StreamSocket.Listen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>backlog</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.Listen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_Listen_Result'>StreamSocket_Listen_Result</a></code>
            </td>
        </tr></table>

### NodeGetFlags {#StreamSocket.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#StreamSocket.NodeGetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.NodeGetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### NodeSetFlags {#StreamSocket.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#StreamSocket.NodeSetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.NodeSetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnOpen {#StreamSocket.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>




#### Response {#StreamSocket.OnOpen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a>?</code>
            </td>
        </tr></table>

### SetAttr {#StreamSocket.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#StreamSocket.SetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes'>NodeAttributes</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBindToDevice {#StreamSocket.SetBindToDevice}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#StreamSocket.SetBindToDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetBindToDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBindToDevice_Result'>BaseSocket_SetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### SetBroadcast {#StreamSocket.SetBroadcast}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>


#### Request {#StreamSocket.SetBroadcast_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetBroadcast_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBroadcast_Result'>BaseSocket_SetBroadcast_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastInterface {#StreamSocket.SetIpMulticastInterface}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>


#### Request {#StreamSocket.SetIpMulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastInterface_Result'>BaseSocket_SetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastLoopback {#StreamSocket.SetIpMulticastLoopback}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>


#### Request {#StreamSocket.SetIpMulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastLoopback_Result'>BaseSocket_SetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastTtl {#StreamSocket.SetIpMulticastTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>


#### Request {#StreamSocket.SetIpMulticastTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastTtl_Result'>BaseSocket_SetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpPacketInfo {#StreamSocket.SetIpPacketInfo}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>


#### Request {#StreamSocket.SetIpPacketInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpPacketInfo_Result'>BaseSocket_SetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### SetIpReceiveTypeOfService {#StreamSocket.SetIpReceiveTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>


#### Request {#StreamSocket.SetIpReceiveTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpReceiveTypeOfService_Result'>BaseSocket_SetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpTtl {#StreamSocket.SetIpTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>


#### Request {#StreamSocket.SetIpTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTtl_Result'>BaseSocket_SetIpTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpTypeOfService {#StreamSocket.SetIpTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>


#### Request {#StreamSocket.SetIpTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTypeOfService_Result'>BaseSocket_SetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastHops {#StreamSocket.SetIpv6MulticastHops}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>


#### Request {#StreamSocket.SetIpv6MulticastHops_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastHops_Result'>BaseSocket_SetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastInterface {#StreamSocket.SetIpv6MulticastInterface}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>


#### Request {#StreamSocket.SetIpv6MulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastInterface_Result'>BaseSocket_SetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastLoopback {#StreamSocket.SetIpv6MulticastLoopback}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>


#### Request {#StreamSocket.SetIpv6MulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastLoopback_Result'>BaseSocket_SetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpv6Only {#StreamSocket.SetIpv6Only}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>


#### Request {#StreamSocket.SetIpv6Only_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6Only_Result'>BaseSocket_SetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### SetIpv6ReceiveTrafficClass {#StreamSocket.SetIpv6ReceiveTrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>


#### Request {#StreamSocket.SetIpv6ReceiveTrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6ReceiveTrafficClass_Result'>BaseSocket_SetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetIpv6TrafficClass {#StreamSocket.SetIpv6TrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code></p>


#### Request {#StreamSocket.SetIpv6TrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6TrafficClass_Result'>BaseSocket_SetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetKeepAlive {#StreamSocket.SetKeepAlive}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>


#### Request {#StreamSocket.SetKeepAlive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetKeepAlive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetKeepAlive_Result'>BaseSocket_SetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### SetLinger {#StreamSocket.SetLinger}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>


#### Request {#StreamSocket.SetLinger_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>linger</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>length_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetLinger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetLinger_Result'>BaseSocket_SetLinger_Result</a></code>
            </td>
        </tr></table>

### SetNoCheck {#StreamSocket.SetNoCheck}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>


#### Request {#StreamSocket.SetNoCheck_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetNoCheck_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetNoCheck_Result'>BaseSocket_SetNoCheck_Result</a></code>
            </td>
        </tr></table>

### SetOutOfBandInline {#StreamSocket.SetOutOfBandInline}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>


#### Request {#StreamSocket.SetOutOfBandInline_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetOutOfBandInline_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetOutOfBandInline_Result'>BaseSocket_SetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### SetReceiveBuffer {#StreamSocket.SetReceiveBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>


#### Request {#StreamSocket.SetReceiveBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetReceiveBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReceiveBuffer_Result'>BaseSocket_SetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### SetReuseAddress {#StreamSocket.SetReuseAddress}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>


#### Request {#StreamSocket.SetReuseAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetReuseAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReuseAddress_Result'>BaseSocket_SetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### SetReusePort {#StreamSocket.SetReusePort}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>


#### Request {#StreamSocket.SetReusePort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetReusePort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReusePort_Result'>BaseSocket_SetReusePort_Result</a></code>
            </td>
        </tr></table>

### SetSendBuffer {#StreamSocket.SetSendBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>


#### Request {#StreamSocket.SetSendBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetSendBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSendBuffer_Result'>BaseSocket_SetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### SetTcpCongestion {#StreamSocket.SetTcpCongestion}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_CONGESTION</code>.</p>


#### Request {#StreamSocket.SetTcpCongestion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#TcpCongestionControl'>TcpCongestionControl</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpCongestion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpCongestion_Result'>StreamSocket_SetTcpCongestion_Result</a></code>
            </td>
        </tr></table>

### SetTcpCork {#StreamSocket.SetTcpCork}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_CORK</code>.</p>


#### Request {#StreamSocket.SetTcpCork_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpCork_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpCork_Result'>StreamSocket_SetTcpCork_Result</a></code>
            </td>
        </tr></table>

### SetTcpDeferAccept {#StreamSocket.SetTcpDeferAccept}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_DEFER_ACCEPT</code>.</p>


#### Request {#StreamSocket.SetTcpDeferAccept_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpDeferAccept_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpDeferAccept_Result'>StreamSocket_SetTcpDeferAccept_Result</a></code>
            </td>
        </tr></table>

### SetTcpKeepAliveCount {#StreamSocket.SetTcpKeepAliveCount}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_KEEPCNT</code>.</p>


#### Request {#StreamSocket.SetTcpKeepAliveCount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpKeepAliveCount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveCount_Result'>StreamSocket_SetTcpKeepAliveCount_Result</a></code>
            </td>
        </tr></table>

### SetTcpKeepAliveIdle {#StreamSocket.SetTcpKeepAliveIdle}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_KEEPIDLE</code>.</p>


#### Request {#StreamSocket.SetTcpKeepAliveIdle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpKeepAliveIdle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveIdle_Result'>StreamSocket_SetTcpKeepAliveIdle_Result</a></code>
            </td>
        </tr></table>

### SetTcpKeepAliveInterval {#StreamSocket.SetTcpKeepAliveInterval}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_KEEPINTVL</code>.</p>


#### Request {#StreamSocket.SetTcpKeepAliveInterval_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpKeepAliveInterval_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveInterval_Result'>StreamSocket_SetTcpKeepAliveInterval_Result</a></code>
            </td>
        </tr></table>

### SetTcpLinger {#StreamSocket.SetTcpLinger}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_LINGER2</code>.</p>


#### Request {#StreamSocket.SetTcpLinger_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_secs</code></td>
            <td>
                <code><a class='link' href='#OptionalUint32'>OptionalUint32</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpLinger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpLinger_Result'>StreamSocket_SetTcpLinger_Result</a></code>
            </td>
        </tr></table>

### SetTcpMaxSegment {#StreamSocket.SetTcpMaxSegment}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_MAXSEG</code>.</p>


#### Request {#StreamSocket.SetTcpMaxSegment_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpMaxSegment_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpMaxSegment_Result'>StreamSocket_SetTcpMaxSegment_Result</a></code>
            </td>
        </tr></table>

### SetTcpNoDelay {#StreamSocket.SetTcpNoDelay}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_NODELAY</code>.</p>


#### Request {#StreamSocket.SetTcpNoDelay_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpNoDelay_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpNoDelay_Result'>StreamSocket_SetTcpNoDelay_Result</a></code>
            </td>
        </tr></table>

### SetTcpQuickAck {#StreamSocket.SetTcpQuickAck}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_QUICKACK</code>.</p>


#### Request {#StreamSocket.SetTcpQuickAck_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpQuickAck_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpQuickAck_Result'>StreamSocket_SetTcpQuickAck_Result</a></code>
            </td>
        </tr></table>

### SetTcpSynCount {#StreamSocket.SetTcpSynCount}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_SYNCNT</code>.</p>


#### Request {#StreamSocket.SetTcpSynCount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpSynCount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpSynCount_Result'>StreamSocket_SetTcpSynCount_Result</a></code>
            </td>
        </tr></table>

### SetTcpUserTimeout {#StreamSocket.SetTcpUserTimeout}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_USER_TIMEOUT</code>.</p>


#### Request {#StreamSocket.SetTcpUserTimeout_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_millis</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpUserTimeout_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpUserTimeout_Result'>StreamSocket_SetTcpUserTimeout_Result</a></code>
            </td>
        </tr></table>

### SetTcpWindowClamp {#StreamSocket.SetTcpWindowClamp}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_WINDOW_CLAMP</code>.</p>


#### Request {#StreamSocket.SetTcpWindowClamp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTcpWindowClamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpWindowClamp_Result'>StreamSocket_SetTcpWindowClamp_Result</a></code>
            </td>
        </tr></table>

### SetTimestamp {#StreamSocket.SetTimestamp}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>


#### Request {#StreamSocket.SetTimestamp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.SetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetTimestamp_Result'>BaseSocket_SetTimestamp_Result</a></code>
            </td>
        </tr></table>

### Shutdown {#StreamSocket.Shutdown}

<p>Shuts down part of the socket.</p>


#### Request {#StreamSocket.Shutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.Shutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Shutdown_Result'>BaseSocket_Shutdown_Result</a></code>
            </td>
        </tr></table>

### Shutdown2 {#StreamSocket.Shutdown2}

<p><b>DEPRECATED </b>- Use Shutdown instead</p>

#### Request {#StreamSocket.Shutdown2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.Shutdown2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Shutdown2_Result'>BaseSocket_Shutdown2_Result</a></code>
            </td>
        </tr></table>

### Sync {#StreamSocket.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#StreamSocket.Sync_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StreamSocket.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BaseSocket_AddIpMembership_Response  {#BaseSocket_AddIpMembership_Response data-text="BaseSocket_AddIpMembership_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=250)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_AddIpv6Membership_Response  {#BaseSocket_AddIpv6Membership_Response data-text="BaseSocket_AddIpv6Membership_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=259)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_Bind_Response  {#BaseSocket_Bind_Response data-text="BaseSocket_Bind_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=37)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_Connect_Response  {#BaseSocket_Connect_Response data-text="BaseSocket_Connect_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=41)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_Disconnect_Response  {#BaseSocket_Disconnect_Response data-text="BaseSocket_Disconnect_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=43)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_DropIpMembership_Response  {#BaseSocket_DropIpMembership_Response data-text="BaseSocket_DropIpMembership_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=254)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_DropIpv6Membership_Response  {#BaseSocket_DropIpv6Membership_Response data-text="BaseSocket_DropIpv6Membership_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=263)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_GetAcceptConn_Response  {#BaseSocket_GetAcceptConn_Response data-text="BaseSocket_GetAcceptConn_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=157)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetAcceptConn_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetBindToDevice_Response  {#BaseSocket_GetBindToDevice_Response data-text="BaseSocket_GetBindToDevice_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=166)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetBindToDevice_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetBroadcast_Response  {#BaseSocket_GetBroadcast_Response data-text="BaseSocket_GetBroadcast_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=82)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetBroadcast_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetError_Response  {#BaseSocket_GetError_Response data-text="BaseSocket_GetError_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=75)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_GetIpMulticastInterface_Response  {#BaseSocket_GetIpMulticastInterface_Response data-text="BaseSocket_GetIpMulticastInterface_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=223)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpMulticastInterface_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpMulticastLoopback_Response  {#BaseSocket_GetIpMulticastLoopback_Response data-text="BaseSocket_GetIpMulticastLoopback_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=243)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpMulticastLoopback_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpMulticastTtl_Response  {#BaseSocket_GetIpMulticastTtl_Response data-text="BaseSocket_GetIpMulticastTtl_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=234)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpMulticastTtl_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpPacketInfo_Response  {#BaseSocket_GetIpPacketInfo_Response data-text="BaseSocket_GetIpPacketInfo_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=204)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpPacketInfo_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpReceiveTypeOfService_Response  {#BaseSocket_GetIpReceiveTypeOfService_Response data-text="BaseSocket_GetIpReceiveTypeOfService_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=213)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpReceiveTypeOfService_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpTtl_Response  {#BaseSocket_GetIpTtl_Response data-text="BaseSocket_GetIpTtl_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=195)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpTtl_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpTypeOfService_Response  {#BaseSocket_GetIpTypeOfService_Response data-text="BaseSocket_GetIpTypeOfService_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=184)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpTypeOfService_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpv6MulticastHops_Response  {#BaseSocket_GetIpv6MulticastHops_Response data-text="BaseSocket_GetIpv6MulticastHops_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=281)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpv6MulticastHops_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpv6MulticastInterface_Response  {#BaseSocket_GetIpv6MulticastInterface_Response data-text="BaseSocket_GetIpv6MulticastInterface_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=270)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpv6MulticastInterface_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpv6MulticastLoopback_Response  {#BaseSocket_GetIpv6MulticastLoopback_Response data-text="BaseSocket_GetIpv6MulticastLoopback_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=290)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpv6MulticastLoopback_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpv6Only_Response  {#BaseSocket_GetIpv6Only_Response data-text="BaseSocket_GetIpv6Only_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=299)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpv6Only_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpv6ReceiveTrafficClass_Response  {#BaseSocket_GetIpv6ReceiveTrafficClass_Response data-text="BaseSocket_GetIpv6ReceiveTrafficClass_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=310)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpv6ReceiveTrafficClass_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpv6TrafficClass_Response  {#BaseSocket_GetIpv6TrafficClass_Response data-text="BaseSocket_GetIpv6TrafficClass_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=323)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpv6TrafficClass_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetKeepAlive_Response  {#BaseSocket_GetKeepAlive_Response data-text="BaseSocket_GetKeepAlive_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=109)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetKeepAlive_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetLinger_Response  {#BaseSocket_GetLinger_Response data-text="BaseSocket_GetLinger_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=137)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetLinger_Response.linger">
            <td><code>linger</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BaseSocket_GetLinger_Response.length_secs">
            <td><code>length_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetNoCheck_Response  {#BaseSocket_GetNoCheck_Response data-text="BaseSocket_GetNoCheck_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=127)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetNoCheck_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetOutOfBandInline_Response  {#BaseSocket_GetOutOfBandInline_Response data-text="BaseSocket_GetOutOfBandInline_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=118)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetOutOfBandInline_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetPeerName_Response  {#BaseSocket_GetPeerName_Response data-text="BaseSocket_GetPeerName_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=49)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetPeerName_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetReceiveBuffer_Response  {#BaseSocket_GetReceiveBuffer_Response data-text="BaseSocket_GetReceiveBuffer_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=100)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetReceiveBuffer_Response.value_bytes">
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetReuseAddress_Response  {#BaseSocket_GetReuseAddress_Response data-text="BaseSocket_GetReuseAddress_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=67)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetReuseAddress_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetReusePort_Response  {#BaseSocket_GetReusePort_Response data-text="BaseSocket_GetReusePort_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=147)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetReusePort_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetSendBuffer_Response  {#BaseSocket_GetSendBuffer_Response data-text="BaseSocket_GetSendBuffer_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=91)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetSendBuffer_Response.value_bytes">
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetSockName_Response  {#BaseSocket_GetSockName_Response data-text="BaseSocket_GetSockName_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=45)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetSockName_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetTimestamp_Response  {#BaseSocket_GetTimestamp_Response data-text="BaseSocket_GetTimestamp_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=175)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetTimestamp_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_SetBindToDevice_Response  {#BaseSocket_SetBindToDevice_Response data-text="BaseSocket_SetBindToDevice_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=164)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetBroadcast_Response  {#BaseSocket_SetBroadcast_Response data-text="BaseSocket_SetBroadcast_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=80)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpMulticastInterface_Response  {#BaseSocket_SetIpMulticastInterface_Response data-text="BaseSocket_SetIpMulticastInterface_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=221)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpMulticastLoopback_Response  {#BaseSocket_SetIpMulticastLoopback_Response data-text="BaseSocket_SetIpMulticastLoopback_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=241)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpMulticastTtl_Response  {#BaseSocket_SetIpMulticastTtl_Response data-text="BaseSocket_SetIpMulticastTtl_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=232)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpPacketInfo_Response  {#BaseSocket_SetIpPacketInfo_Response data-text="BaseSocket_SetIpPacketInfo_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=202)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpReceiveTypeOfService_Response  {#BaseSocket_SetIpReceiveTypeOfService_Response data-text="BaseSocket_SetIpReceiveTypeOfService_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=211)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpTtl_Response  {#BaseSocket_SetIpTtl_Response data-text="BaseSocket_SetIpTtl_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=193)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpTypeOfService_Response  {#BaseSocket_SetIpTypeOfService_Response data-text="BaseSocket_SetIpTypeOfService_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=182)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpv6MulticastHops_Response  {#BaseSocket_SetIpv6MulticastHops_Response data-text="BaseSocket_SetIpv6MulticastHops_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=279)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpv6MulticastInterface_Response  {#BaseSocket_SetIpv6MulticastInterface_Response data-text="BaseSocket_SetIpv6MulticastInterface_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=268)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpv6MulticastLoopback_Response  {#BaseSocket_SetIpv6MulticastLoopback_Response data-text="BaseSocket_SetIpv6MulticastLoopback_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=288)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpv6Only_Response  {#BaseSocket_SetIpv6Only_Response data-text="BaseSocket_SetIpv6Only_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=297)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpv6ReceiveTrafficClass_Response  {#BaseSocket_SetIpv6ReceiveTrafficClass_Response data-text="BaseSocket_SetIpv6ReceiveTrafficClass_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=308)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpv6TrafficClass_Response  {#BaseSocket_SetIpv6TrafficClass_Response data-text="BaseSocket_SetIpv6TrafficClass_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=321)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetKeepAlive_Response  {#BaseSocket_SetKeepAlive_Response data-text="BaseSocket_SetKeepAlive_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=107)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetLinger_Response  {#BaseSocket_SetLinger_Response data-text="BaseSocket_SetLinger_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=135)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetNoCheck_Response  {#BaseSocket_SetNoCheck_Response data-text="BaseSocket_SetNoCheck_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=125)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetOutOfBandInline_Response  {#BaseSocket_SetOutOfBandInline_Response data-text="BaseSocket_SetOutOfBandInline_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=116)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetReceiveBuffer_Response  {#BaseSocket_SetReceiveBuffer_Response data-text="BaseSocket_SetReceiveBuffer_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=98)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetReuseAddress_Response  {#BaseSocket_SetReuseAddress_Response data-text="BaseSocket_SetReuseAddress_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=65)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetReusePort_Response  {#BaseSocket_SetReusePort_Response data-text="BaseSocket_SetReusePort_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=145)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetSendBuffer_Response  {#BaseSocket_SetSendBuffer_Response data-text="BaseSocket_SetSendBuffer_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=89)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetTimestamp_Response  {#BaseSocket_SetTimestamp_Response data-text="BaseSocket_SetTimestamp_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=173)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_Shutdown2_Response  {#BaseSocket_Shutdown2_Response data-text="BaseSocket_Shutdown2_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=60)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_Shutdown_Response  {#BaseSocket_Shutdown_Response data-text="BaseSocket_Shutdown_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=55)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DatagramSocket_GetInfo_Response  {#DatagramSocket_GetInfo_Response data-text="DatagramSocket_GetInfo_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=438)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocket_GetInfo_Response.domain">
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='#Domain'>Domain</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocket_GetInfo_Response.proto">
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketProtocol'>DatagramSocketProtocol</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocket_RecvMsg_Response  {#DatagramSocket_RecvMsg_Response data-text="DatagramSocket_RecvMsg_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=409)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocket_RecvMsg_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocket_RecvMsg_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocket_RecvMsg_Response.control">
            <td><code>control</code></td>
            <td>
                <code><a class='link' href='#RecvControlData'>RecvControlData</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocket_RecvMsg_Response.truncated">
            <td><code>truncated</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocket_SendMsg_Response  {#DatagramSocket_SendMsg_Response data-text="DatagramSocket_SendMsg_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=430)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocket_SendMsg_Response.len">
            <td><code>len</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Empty  {#Empty data-text="Empty"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=360)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### IpMulticastMembership  {#IpMulticastMembership data-text="IpMulticastMembership"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=329)*

<p>IPv4 multicast membership options.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="IpMulticastMembership.iface">
            <td><code>iface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
            <td><p>Interface index for membership.</p>

</td>
            <td>No default</td>
        </tr><tr id="IpMulticastMembership.local_addr">
            <td><code>local_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td><p>Local interface address requesting or relinquishing ownership.</p>

</td>
            <td>No default</td>
        </tr><tr id="IpMulticastMembership.mcast_addr">
            <td><code>mcast_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td><p>Address of the multicast group the membership refers to.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Ipv6MulticastMembership  {#Ipv6MulticastMembership data-text="Ipv6MulticastMembership"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=339)*

<p>IPv6 multicast membership options.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ipv6MulticastMembership.iface">
            <td><code>iface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
            <td><p>Interface index for membership.</p>

</td>
            <td>No default</td>
        </tr><tr id="Ipv6MulticastMembership.mcast_addr">
            <td><code>mcast_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6Address'>Ipv6Address</a></code>
            </td>
            <td><p>Address of the multicast group the membership refers to.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Provider_DatagramSocket_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Provider_DatagramSocket_Response data-text="Provider_DatagramSocket_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=790)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_DatagramSocket_Response.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket'>DatagramSocket</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Provider_InterfaceIndexToName_Response  {#Provider_InterfaceIndexToName_Response data-text="Provider_InterfaceIndexToName_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=798)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_InterfaceIndexToName_Response.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Provider_InterfaceNameToFlags_Response  {#Provider_InterfaceNameToFlags_Response data-text="Provider_InterfaceNameToFlags_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=812)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_InterfaceNameToFlags_Response.flags">
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#InterfaceFlags'>InterfaceFlags</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Provider_InterfaceNameToIndex_Response  {#Provider_InterfaceNameToIndex_Response data-text="Provider_InterfaceNameToIndex_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=805)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_InterfaceNameToIndex_Response.index">
            <td><code>index</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Provider_StreamSocket_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Provider_StreamSocket_Response data-text="Provider_StreamSocket_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=783)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_StreamSocket_Response.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#StreamSocket'>StreamSocket</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_Accept_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StreamSocket_Accept_Response data-text="StreamSocket_Accept_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=463)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_Accept_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StreamSocket_Accept_Response.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#StreamSocket'>StreamSocket</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetInfo_Response  {#StreamSocket_GetInfo_Response data-text="StreamSocket_GetInfo_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=469)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetInfo_Response.domain">
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='#Domain'>Domain</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StreamSocket_GetInfo_Response.proto">
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#StreamSocketProtocol'>StreamSocketProtocol</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpCongestion_Response  {#StreamSocket_GetTcpCongestion_Response data-text="StreamSocket_GetTcpCongestion_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=583)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpCongestion_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#TcpCongestionControl'>TcpCongestionControl</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpCork_Response  {#StreamSocket_GetTcpCork_Response data-text="StreamSocket_GetTcpCork_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=497)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpCork_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpDeferAccept_Response  {#StreamSocket_GetTcpDeferAccept_Response data-text="StreamSocket_GetTcpDeferAccept_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=551)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpDeferAccept_Response.value_secs">
            <td><code>value_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpInfo_Response  {#StreamSocket_GetTcpInfo_Response data-text="StreamSocket_GetTcpInfo_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=565)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#TcpInfo'>TcpInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpKeepAliveCount_Response  {#StreamSocket_GetTcpKeepAliveCount_Response data-text="StreamSocket_GetTcpKeepAliveCount_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=524)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpKeepAliveCount_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpKeepAliveIdle_Response  {#StreamSocket_GetTcpKeepAliveIdle_Response data-text="StreamSocket_GetTcpKeepAliveIdle_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=506)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpKeepAliveIdle_Response.value_secs">
            <td><code>value_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpKeepAliveInterval_Response  {#StreamSocket_GetTcpKeepAliveInterval_Response data-text="StreamSocket_GetTcpKeepAliveInterval_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=515)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpKeepAliveInterval_Response.value_secs">
            <td><code>value_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpLinger_Response  {#StreamSocket_GetTcpLinger_Response data-text="StreamSocket_GetTcpLinger_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=542)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpLinger_Response.value_secs">
            <td><code>value_secs</code></td>
            <td>
                <code><a class='link' href='#OptionalUint32'>OptionalUint32</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpMaxSegment_Response  {#StreamSocket_GetTcpMaxSegment_Response data-text="StreamSocket_GetTcpMaxSegment_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=488)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpMaxSegment_Response.value_bytes">
            <td><code>value_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpNoDelay_Response  {#StreamSocket_GetTcpNoDelay_Response data-text="StreamSocket_GetTcpNoDelay_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=479)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpNoDelay_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpQuickAck_Response  {#StreamSocket_GetTcpQuickAck_Response data-text="StreamSocket_GetTcpQuickAck_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=574)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpQuickAck_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpSynCount_Response  {#StreamSocket_GetTcpSynCount_Response data-text="StreamSocket_GetTcpSynCount_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=533)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpSynCount_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpUserTimeout_Response  {#StreamSocket_GetTcpUserTimeout_Response data-text="StreamSocket_GetTcpUserTimeout_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=592)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpUserTimeout_Response.value_millis">
            <td><code>value_millis</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpWindowClamp_Response  {#StreamSocket_GetTcpWindowClamp_Response data-text="StreamSocket_GetTcpWindowClamp_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=560)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpWindowClamp_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_Listen_Response  {#StreamSocket_Listen_Response data-text="StreamSocket_Listen_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=459)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpCongestion_Response  {#StreamSocket_SetTcpCongestion_Response data-text="StreamSocket_SetTcpCongestion_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=581)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpCork_Response  {#StreamSocket_SetTcpCork_Response data-text="StreamSocket_SetTcpCork_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=495)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpDeferAccept_Response  {#StreamSocket_SetTcpDeferAccept_Response data-text="StreamSocket_SetTcpDeferAccept_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=549)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpKeepAliveCount_Response  {#StreamSocket_SetTcpKeepAliveCount_Response data-text="StreamSocket_SetTcpKeepAliveCount_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=522)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpKeepAliveIdle_Response  {#StreamSocket_SetTcpKeepAliveIdle_Response data-text="StreamSocket_SetTcpKeepAliveIdle_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=504)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpKeepAliveInterval_Response  {#StreamSocket_SetTcpKeepAliveInterval_Response data-text="StreamSocket_SetTcpKeepAliveInterval_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=513)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpLinger_Response  {#StreamSocket_SetTcpLinger_Response data-text="StreamSocket_SetTcpLinger_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=540)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpMaxSegment_Response  {#StreamSocket_SetTcpMaxSegment_Response data-text="StreamSocket_SetTcpMaxSegment_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=486)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpNoDelay_Response  {#StreamSocket_SetTcpNoDelay_Response data-text="StreamSocket_SetTcpNoDelay_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=477)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpQuickAck_Response  {#StreamSocket_SetTcpQuickAck_Response data-text="StreamSocket_SetTcpQuickAck_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=572)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpSynCount_Response  {#StreamSocket_SetTcpSynCount_Response data-text="StreamSocket_SetTcpSynCount_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=531)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpUserTimeout_Response  {#StreamSocket_SetTcpUserTimeout_Response data-text="StreamSocket_SetTcpUserTimeout_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=590)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpWindowClamp_Response  {#StreamSocket_SetTcpWindowClamp_Response data-text="StreamSocket_SetTcpWindowClamp_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=558)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### DatagramSocketProtocol [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DatagramSocketProtocol}
Type: <code>uint32</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=727)*

<p>Protocols supported by <a class='link' href='#DatagramSocket'>DatagramSocket</a>.</p>
<p><code>DatagramSocketProtocol</code> enumerates the protocols supported by the network stack over datagram
sockets.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DatagramSocketProtocol.UDP">
            <td><code>UDP</code></td>
            <td><code>1</code></td>
            <td><p>UDP (User Datagram Protocol).</p>
<p>A UDP socket is equivalent to the POSIX API of <code>SOCK_DGRAM</code> with a protocol of 0 or
<code>IPPROTO_UDP</code>.</p>

</td>
        </tr><tr id="DatagramSocketProtocol.ICMP_ECHO">
            <td><code>ICMP_ECHO</code></td>
            <td><code>2</code></td>
            <td><p>ICMP (Internet Control Message Protocol) echo.</p>
<p>An ICMP echo socket is equivalent to the POSIX API of <code>SOCK_DGRAM</code> with a protocol of
<code>IPPROTO_ICMP</code> <code>IPPROTO_ICMPV6</code> (depending on provided domain).</p>
<p>Datagrams sent over an ICMP echo socket <em>must</em> have a valid ICMP or ICMPv6 echo header.</p>

</td>
        </tr></table>

### Domain [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Domain}
Type: <code>int16</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=713)*

<p>A socket's domain.</p>
<p>Determines the addressing domain for a socket.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Domain.IPV4">
            <td><code>IPV4</code></td>
            <td><code>0</code></td>
            <td><p>An IPv4 socket. Equivalent to <code>AF_INET</code>.</p>

</td>
        </tr><tr id="Domain.IPV6">
            <td><code>IPV6</code></td>
            <td><code>1</code></td>
            <td><p>An IPv6 socket. Equivalent to <code>AF_INET6</code>.</p>

</td>
        </tr></table>

### StreamSocketProtocol [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StreamSocketProtocol}
Type: <code>uint32</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=746)*

<p>Protocols supported by <a class='link' href='#StreamSocket'>StreamSocket</a>.</p>
<p><code>StreamSocketProtocol</code> enumerates the protocols supported by the network stack over stream
sockets.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StreamSocketProtocol.TCP">
            <td><code>TCP</code></td>
            <td><code>0</code></td>
            <td><p>TCP (Transmission Control Protocol).</p>
<p>A TCP socket is equivalent to the POSIX API of <code>SOCK_STREAM</code> with a protocol of 0 or
<code>IPPROTO_TCP</code>.</p>

</td>
        </tr></table>

### TcpCongestionControl [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TcpCongestionControl}
Type: <code>uint32</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=602)*

<p>TCP congestion control modes.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TcpCongestionControl.RENO">
            <td><code>RENO</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="TcpCongestionControl.CUBIC">
            <td><code>CUBIC</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### TcpCongestionControlState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TcpCongestionControlState}
Type: <code>uint32</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=623)*

<p>TCP congestion control state machine state.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TcpCongestionControlState.OPEN">
            <td><code>OPEN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="TcpCongestionControlState.DISORDER">
            <td><code>DISORDER</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="TcpCongestionControlState.CONGESTION_WINDOW_REDUCED">
            <td><code>CONGESTION_WINDOW_REDUCED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="TcpCongestionControlState.RECOVERY">
            <td><code>RECOVERY</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="TcpCongestionControlState.LOSS">
            <td><code>LOSS</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### TcpState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TcpState}
Type: <code>uint32</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=608)*

<p>TCP state machine state.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TcpState.ESTABLISHED">
            <td><code>ESTABLISHED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="TcpState.SYN_SENT">
            <td><code>SYN_SENT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="TcpState.SYN_RECV">
            <td><code>SYN_RECV</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="TcpState.FIN_WAIT1">
            <td><code>FIN_WAIT1</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="TcpState.FIN_WAIT2">
            <td><code>FIN_WAIT2</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="TcpState.TIME_WAIT">
            <td><code>TIME_WAIT</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="TcpState.CLOSE">
            <td><code>CLOSE</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="TcpState.CLOSE_WAIT">
            <td><code>CLOSE_WAIT</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="TcpState.LAST_ACK">
            <td><code>LAST_ACK</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="TcpState.LISTEN">
            <td><code>LISTEN</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="TcpState.CLOSING">
            <td><code>CLOSING</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### InterfaceAddresses  {#InterfaceAddresses data-text="InterfaceAddresses"}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=692)*

<p>Holds information about an interface and its addresses.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="InterfaceAddresses.id">
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>ID of the interface.</p>

</td>
        </tr><tr id="InterfaceAddresses.name">
            <td>2</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
            <td><p>Name of the interface.</p>

</td>
        </tr><tr id="InterfaceAddresses.flags">
            <td>3</td>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Contains the interface flags, as returned by the SIOCGIFFLAGS ioctl
operation.</p>
<p>TODO(fxbug.dev/64758): remove this once all clients are transitioned to
use more strongly-typed <code>interface_flags</code>.</p>

</td>
        </tr><tr id="InterfaceAddresses.addresses">
            <td>4</td>
            <td><code>addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a>&gt;</code>
            </td>
            <td><p>All addresses currently assigned to the interface.</p>

</td>
        </tr><tr id="InterfaceAddresses.interface_flags">
            <td>5</td>
            <td><code>interface_flags</code></td>
            <td>
                <code><a class='link' href='#InterfaceFlags'>InterfaceFlags</a></code>
            </td>
            <td><p>Contains the interface flags, as returned by the SIOCGIFFLAGS ioctl
operation.</p>

</td>
        </tr></table>

### RecvControlData  {#RecvControlData data-text="RecvControlData"}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=366)*

<p>Ancillary data for received datagram sockets.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### SendControlData  {#SendControlData data-text="SendControlData"}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=363)*

<p>Ancillary data for sending datagram sockets.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### TcpInfo  {#TcpInfo data-text="TcpInfo"}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=632)*

<p>TCP protocol state.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TcpInfo.state">
            <td>1</td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#TcpState'>TcpState</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.ca_state">
            <td>2</td>
            <td><code>ca_state</code></td>
            <td>
                <code><a class='link' href='#TcpCongestionControlState'>TcpCongestionControlState</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>3</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>4</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>5</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>6</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>7</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>8</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>9</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>10</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.rto_usec">
            <td>11</td>
            <td><code>rto_usec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>12</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>13</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>14</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>15</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>16</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>17</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>18</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>19</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>20</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>21</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>22</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>23</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>24</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>25</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.rtt_usec">
            <td>26</td>
            <td><code>rtt_usec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.rtt_var_usec">
            <td>27</td>
            <td><code>rtt_var_usec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.snd_ssthresh">
            <td>28</td>
            <td><code>snd_ssthresh</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.snd_cwnd">
            <td>29</td>
            <td><code>snd_cwnd</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>30</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>31</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>32</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>33</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>34</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>35</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>36</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>37</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>38</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>39</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>40</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>41</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>42</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>43</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>44</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>45</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>46</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>47</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>48</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>49</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>50</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>51</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>52</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>53</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.reorder_seen">
            <td>54</td>
            <td><code>reorder_seen</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>55</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="TcpInfo.">
            <td>56</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### BaseSocket_AddIpMembership_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_AddIpMembership_Result data-text="BaseSocket_AddIpMembership_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=250)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_AddIpMembership_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpMembership_Response'>BaseSocket_AddIpMembership_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_AddIpMembership_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_AddIpv6Membership_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_AddIpv6Membership_Result data-text="BaseSocket_AddIpv6Membership_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=259)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_AddIpv6Membership_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpv6Membership_Response'>BaseSocket_AddIpv6Membership_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_AddIpv6Membership_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_Bind_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_Bind_Result data-text="BaseSocket_Bind_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=37)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_Bind_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Bind_Response'>BaseSocket_Bind_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_Bind_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_Connect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_Connect_Result data-text="BaseSocket_Connect_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_Connect_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Connect_Response'>BaseSocket_Connect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_Connect_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_Disconnect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_Disconnect_Result data-text="BaseSocket_Disconnect_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=43)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_Disconnect_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Disconnect_Response'>BaseSocket_Disconnect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_Disconnect_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_DropIpMembership_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_DropIpMembership_Result data-text="BaseSocket_DropIpMembership_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=254)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_DropIpMembership_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpMembership_Response'>BaseSocket_DropIpMembership_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_DropIpMembership_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_DropIpv6Membership_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_DropIpv6Membership_Result data-text="BaseSocket_DropIpv6Membership_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=263)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_DropIpv6Membership_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpv6Membership_Response'>BaseSocket_DropIpv6Membership_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_DropIpv6Membership_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetAcceptConn_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetAcceptConn_Result data-text="BaseSocket_GetAcceptConn_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=157)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetAcceptConn_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetAcceptConn_Response'>BaseSocket_GetAcceptConn_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetAcceptConn_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetBindToDevice_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetBindToDevice_Result data-text="BaseSocket_GetBindToDevice_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=166)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetBindToDevice_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBindToDevice_Response'>BaseSocket_GetBindToDevice_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetBindToDevice_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetBroadcast_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetBroadcast_Result data-text="BaseSocket_GetBroadcast_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=82)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetBroadcast_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBroadcast_Response'>BaseSocket_GetBroadcast_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetBroadcast_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetError_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetError_Result data-text="BaseSocket_GetError_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=75)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetError_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetError_Response'>BaseSocket_GetError_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetError_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpMulticastInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpMulticastInterface_Result data-text="BaseSocket_GetIpMulticastInterface_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=223)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpMulticastInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastInterface_Response'>BaseSocket_GetIpMulticastInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpMulticastInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpMulticastLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpMulticastLoopback_Result data-text="BaseSocket_GetIpMulticastLoopback_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=243)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpMulticastLoopback_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastLoopback_Response'>BaseSocket_GetIpMulticastLoopback_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpMulticastLoopback_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpMulticastTtl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpMulticastTtl_Result data-text="BaseSocket_GetIpMulticastTtl_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=234)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpMulticastTtl_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastTtl_Response'>BaseSocket_GetIpMulticastTtl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpMulticastTtl_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpPacketInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpPacketInfo_Result data-text="BaseSocket_GetIpPacketInfo_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=204)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpPacketInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpPacketInfo_Response'>BaseSocket_GetIpPacketInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpPacketInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpReceiveTypeOfService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpReceiveTypeOfService_Result data-text="BaseSocket_GetIpReceiveTypeOfService_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=213)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpReceiveTypeOfService_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpReceiveTypeOfService_Response'>BaseSocket_GetIpReceiveTypeOfService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpReceiveTypeOfService_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpTtl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpTtl_Result data-text="BaseSocket_GetIpTtl_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=195)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpTtl_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpTtl_Response'>BaseSocket_GetIpTtl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpTtl_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpTypeOfService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpTypeOfService_Result data-text="BaseSocket_GetIpTypeOfService_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=184)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpTypeOfService_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpTypeOfService_Response'>BaseSocket_GetIpTypeOfService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpTypeOfService_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpv6MulticastHops_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpv6MulticastHops_Result data-text="BaseSocket_GetIpv6MulticastHops_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=281)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpv6MulticastHops_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastHops_Response'>BaseSocket_GetIpv6MulticastHops_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpv6MulticastHops_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpv6MulticastInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpv6MulticastInterface_Result data-text="BaseSocket_GetIpv6MulticastInterface_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=270)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpv6MulticastInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastInterface_Response'>BaseSocket_GetIpv6MulticastInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpv6MulticastInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpv6MulticastLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpv6MulticastLoopback_Result data-text="BaseSocket_GetIpv6MulticastLoopback_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=290)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpv6MulticastLoopback_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastLoopback_Response'>BaseSocket_GetIpv6MulticastLoopback_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpv6MulticastLoopback_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpv6Only_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpv6Only_Result data-text="BaseSocket_GetIpv6Only_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=299)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpv6Only_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6Only_Response'>BaseSocket_GetIpv6Only_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpv6Only_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpv6ReceiveTrafficClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpv6ReceiveTrafficClass_Result data-text="BaseSocket_GetIpv6ReceiveTrafficClass_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=310)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpv6ReceiveTrafficClass_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6ReceiveTrafficClass_Response'>BaseSocket_GetIpv6ReceiveTrafficClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpv6ReceiveTrafficClass_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetIpv6TrafficClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetIpv6TrafficClass_Result data-text="BaseSocket_GetIpv6TrafficClass_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=323)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpv6TrafficClass_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6TrafficClass_Response'>BaseSocket_GetIpv6TrafficClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetIpv6TrafficClass_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetKeepAlive_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetKeepAlive_Result data-text="BaseSocket_GetKeepAlive_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=109)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetKeepAlive_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetKeepAlive_Response'>BaseSocket_GetKeepAlive_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetKeepAlive_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetLinger_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetLinger_Result data-text="BaseSocket_GetLinger_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=137)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetLinger_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetLinger_Response'>BaseSocket_GetLinger_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetLinger_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetNoCheck_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetNoCheck_Result data-text="BaseSocket_GetNoCheck_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=127)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetNoCheck_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetNoCheck_Response'>BaseSocket_GetNoCheck_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetNoCheck_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetOutOfBandInline_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetOutOfBandInline_Result data-text="BaseSocket_GetOutOfBandInline_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=118)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetOutOfBandInline_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetOutOfBandInline_Response'>BaseSocket_GetOutOfBandInline_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetOutOfBandInline_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetPeerName_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetPeerName_Result data-text="BaseSocket_GetPeerName_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetPeerName_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetPeerName_Response'>BaseSocket_GetPeerName_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetPeerName_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetReceiveBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetReceiveBuffer_Result data-text="BaseSocket_GetReceiveBuffer_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=100)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetReceiveBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReceiveBuffer_Response'>BaseSocket_GetReceiveBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetReceiveBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetReuseAddress_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetReuseAddress_Result data-text="BaseSocket_GetReuseAddress_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=67)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetReuseAddress_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReuseAddress_Response'>BaseSocket_GetReuseAddress_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetReuseAddress_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetReusePort_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetReusePort_Result data-text="BaseSocket_GetReusePort_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=147)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetReusePort_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReusePort_Response'>BaseSocket_GetReusePort_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetReusePort_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetSendBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetSendBuffer_Result data-text="BaseSocket_GetSendBuffer_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=91)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetSendBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSendBuffer_Response'>BaseSocket_GetSendBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetSendBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetSockName_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetSockName_Result data-text="BaseSocket_GetSockName_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetSockName_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSockName_Response'>BaseSocket_GetSockName_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetSockName_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetTimestamp_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetTimestamp_Result data-text="BaseSocket_GetTimestamp_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=175)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetTimestamp_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetTimestamp_Response'>BaseSocket_GetTimestamp_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetTimestamp_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetBindToDevice_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetBindToDevice_Result data-text="BaseSocket_SetBindToDevice_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=164)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetBindToDevice_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBindToDevice_Response'>BaseSocket_SetBindToDevice_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetBindToDevice_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetBroadcast_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetBroadcast_Result data-text="BaseSocket_SetBroadcast_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=80)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetBroadcast_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBroadcast_Response'>BaseSocket_SetBroadcast_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetBroadcast_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpMulticastInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpMulticastInterface_Result data-text="BaseSocket_SetIpMulticastInterface_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=221)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpMulticastInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastInterface_Response'>BaseSocket_SetIpMulticastInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpMulticastInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpMulticastLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpMulticastLoopback_Result data-text="BaseSocket_SetIpMulticastLoopback_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=241)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpMulticastLoopback_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastLoopback_Response'>BaseSocket_SetIpMulticastLoopback_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpMulticastLoopback_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpMulticastTtl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpMulticastTtl_Result data-text="BaseSocket_SetIpMulticastTtl_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=232)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpMulticastTtl_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastTtl_Response'>BaseSocket_SetIpMulticastTtl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpMulticastTtl_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpPacketInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpPacketInfo_Result data-text="BaseSocket_SetIpPacketInfo_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=202)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpPacketInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpPacketInfo_Response'>BaseSocket_SetIpPacketInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpPacketInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpReceiveTypeOfService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpReceiveTypeOfService_Result data-text="BaseSocket_SetIpReceiveTypeOfService_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=211)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpReceiveTypeOfService_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpReceiveTypeOfService_Response'>BaseSocket_SetIpReceiveTypeOfService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpReceiveTypeOfService_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpTtl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpTtl_Result data-text="BaseSocket_SetIpTtl_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=193)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpTtl_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTtl_Response'>BaseSocket_SetIpTtl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpTtl_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpTypeOfService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpTypeOfService_Result data-text="BaseSocket_SetIpTypeOfService_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=182)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpTypeOfService_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTypeOfService_Response'>BaseSocket_SetIpTypeOfService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpTypeOfService_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpv6MulticastHops_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpv6MulticastHops_Result data-text="BaseSocket_SetIpv6MulticastHops_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=279)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpv6MulticastHops_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastHops_Response'>BaseSocket_SetIpv6MulticastHops_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpv6MulticastHops_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpv6MulticastInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpv6MulticastInterface_Result data-text="BaseSocket_SetIpv6MulticastInterface_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=268)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpv6MulticastInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastInterface_Response'>BaseSocket_SetIpv6MulticastInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpv6MulticastInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpv6MulticastLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpv6MulticastLoopback_Result data-text="BaseSocket_SetIpv6MulticastLoopback_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=288)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpv6MulticastLoopback_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastLoopback_Response'>BaseSocket_SetIpv6MulticastLoopback_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpv6MulticastLoopback_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpv6Only_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpv6Only_Result data-text="BaseSocket_SetIpv6Only_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=297)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpv6Only_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6Only_Response'>BaseSocket_SetIpv6Only_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpv6Only_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpv6ReceiveTrafficClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpv6ReceiveTrafficClass_Result data-text="BaseSocket_SetIpv6ReceiveTrafficClass_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=308)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpv6ReceiveTrafficClass_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6ReceiveTrafficClass_Response'>BaseSocket_SetIpv6ReceiveTrafficClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpv6ReceiveTrafficClass_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetIpv6TrafficClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetIpv6TrafficClass_Result data-text="BaseSocket_SetIpv6TrafficClass_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=321)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpv6TrafficClass_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6TrafficClass_Response'>BaseSocket_SetIpv6TrafficClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetIpv6TrafficClass_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetKeepAlive_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetKeepAlive_Result data-text="BaseSocket_SetKeepAlive_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=107)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetKeepAlive_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetKeepAlive_Response'>BaseSocket_SetKeepAlive_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetKeepAlive_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetLinger_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetLinger_Result data-text="BaseSocket_SetLinger_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=135)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetLinger_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetLinger_Response'>BaseSocket_SetLinger_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetLinger_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetNoCheck_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetNoCheck_Result data-text="BaseSocket_SetNoCheck_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=125)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetNoCheck_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetNoCheck_Response'>BaseSocket_SetNoCheck_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetNoCheck_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetOutOfBandInline_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetOutOfBandInline_Result data-text="BaseSocket_SetOutOfBandInline_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=116)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetOutOfBandInline_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetOutOfBandInline_Response'>BaseSocket_SetOutOfBandInline_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetOutOfBandInline_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetReceiveBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetReceiveBuffer_Result data-text="BaseSocket_SetReceiveBuffer_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=98)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetReceiveBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReceiveBuffer_Response'>BaseSocket_SetReceiveBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetReceiveBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetReuseAddress_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetReuseAddress_Result data-text="BaseSocket_SetReuseAddress_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=65)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetReuseAddress_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReuseAddress_Response'>BaseSocket_SetReuseAddress_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetReuseAddress_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetReusePort_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetReusePort_Result data-text="BaseSocket_SetReusePort_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=145)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetReusePort_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReusePort_Response'>BaseSocket_SetReusePort_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetReusePort_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetSendBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetSendBuffer_Result data-text="BaseSocket_SetSendBuffer_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=89)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetSendBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSendBuffer_Response'>BaseSocket_SetSendBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetSendBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetTimestamp_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetTimestamp_Result data-text="BaseSocket_SetTimestamp_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=173)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetTimestamp_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetTimestamp_Response'>BaseSocket_SetTimestamp_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetTimestamp_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_Shutdown2_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_Shutdown2_Result data-text="BaseSocket_Shutdown2_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=60)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_Shutdown2_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Shutdown2_Response'>BaseSocket_Shutdown2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_Shutdown2_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_Shutdown_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_Shutdown_Result data-text="BaseSocket_Shutdown_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_Shutdown_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Shutdown_Response'>BaseSocket_Shutdown_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_Shutdown_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DatagramSocket_GetInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DatagramSocket_GetInfo_Result data-text="DatagramSocket_GetInfo_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=438)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocket_GetInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_GetInfo_Response'>DatagramSocket_GetInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DatagramSocket_GetInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DatagramSocket_RecvMsg_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DatagramSocket_RecvMsg_Result data-text="DatagramSocket_RecvMsg_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=409)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocket_RecvMsg_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_RecvMsg_Response'>DatagramSocket_RecvMsg_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DatagramSocket_RecvMsg_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DatagramSocket_SendMsg_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DatagramSocket_SendMsg_Result data-text="DatagramSocket_SendMsg_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=430)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocket_SendMsg_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_SendMsg_Response'>DatagramSocket_SendMsg_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DatagramSocket_SendMsg_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### OptionalUint32 [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#OptionalUint32 data-text="OptionalUint32"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=355)*

<p>An optional uint32 value.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="OptionalUint32.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="OptionalUint32.unset">
            <td><code>unset</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td>
</td>
        </tr></table>

### OptionalUint8 [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#OptionalUint8 data-text="OptionalUint8"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=348)*

<p>An optional byte value.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="OptionalUint8.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr><tr id="OptionalUint8.unset">
            <td><code>unset</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Provider_DatagramSocket_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Provider_DatagramSocket_Result data-text="Provider_DatagramSocket_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=790)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Provider_DatagramSocket_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_DatagramSocket_Response'>Provider_DatagramSocket_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Provider_DatagramSocket_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Provider_InterfaceIndexToName_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Provider_InterfaceIndexToName_Result data-text="Provider_InterfaceIndexToName_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=798)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Provider_InterfaceIndexToName_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceIndexToName_Response'>Provider_InterfaceIndexToName_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Provider_InterfaceIndexToName_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Provider_InterfaceNameToFlags_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Provider_InterfaceNameToFlags_Result data-text="Provider_InterfaceNameToFlags_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=812)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Provider_InterfaceNameToFlags_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceNameToFlags_Response'>Provider_InterfaceNameToFlags_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Provider_InterfaceNameToFlags_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Provider_InterfaceNameToIndex_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Provider_InterfaceNameToIndex_Result data-text="Provider_InterfaceNameToIndex_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=805)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Provider_InterfaceNameToIndex_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceNameToIndex_Response'>Provider_InterfaceNameToIndex_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Provider_InterfaceNameToIndex_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Provider_StreamSocket_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Provider_StreamSocket_Result data-text="Provider_StreamSocket_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=783)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Provider_StreamSocket_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_StreamSocket_Response'>Provider_StreamSocket_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Provider_StreamSocket_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_Accept_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StreamSocket_Accept_Result data-text="StreamSocket_Accept_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=463)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_Accept_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_Accept_Response'>StreamSocket_Accept_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_Accept_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetInfo_Result data-text="StreamSocket_GetInfo_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=469)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetInfo_Response'>StreamSocket_GetInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpCongestion_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpCongestion_Result data-text="StreamSocket_GetTcpCongestion_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=583)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpCongestion_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpCongestion_Response'>StreamSocket_GetTcpCongestion_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpCongestion_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpCork_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpCork_Result data-text="StreamSocket_GetTcpCork_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=497)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpCork_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpCork_Response'>StreamSocket_GetTcpCork_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpCork_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpDeferAccept_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpDeferAccept_Result data-text="StreamSocket_GetTcpDeferAccept_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=551)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpDeferAccept_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpDeferAccept_Response'>StreamSocket_GetTcpDeferAccept_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpDeferAccept_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpInfo_Result data-text="StreamSocket_GetTcpInfo_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=565)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpInfo_Response'>StreamSocket_GetTcpInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpKeepAliveCount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpKeepAliveCount_Result data-text="StreamSocket_GetTcpKeepAliveCount_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=524)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpKeepAliveCount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveCount_Response'>StreamSocket_GetTcpKeepAliveCount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpKeepAliveCount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpKeepAliveIdle_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpKeepAliveIdle_Result data-text="StreamSocket_GetTcpKeepAliveIdle_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=506)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpKeepAliveIdle_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveIdle_Response'>StreamSocket_GetTcpKeepAliveIdle_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpKeepAliveIdle_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpKeepAliveInterval_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpKeepAliveInterval_Result data-text="StreamSocket_GetTcpKeepAliveInterval_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=515)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpKeepAliveInterval_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveInterval_Response'>StreamSocket_GetTcpKeepAliveInterval_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpKeepAliveInterval_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpLinger_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpLinger_Result data-text="StreamSocket_GetTcpLinger_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=542)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpLinger_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpLinger_Response'>StreamSocket_GetTcpLinger_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpLinger_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpMaxSegment_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpMaxSegment_Result data-text="StreamSocket_GetTcpMaxSegment_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=488)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpMaxSegment_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpMaxSegment_Response'>StreamSocket_GetTcpMaxSegment_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpMaxSegment_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpNoDelay_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpNoDelay_Result data-text="StreamSocket_GetTcpNoDelay_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=479)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpNoDelay_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpNoDelay_Response'>StreamSocket_GetTcpNoDelay_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpNoDelay_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpQuickAck_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpQuickAck_Result data-text="StreamSocket_GetTcpQuickAck_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=574)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpQuickAck_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpQuickAck_Response'>StreamSocket_GetTcpQuickAck_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpQuickAck_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpSynCount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpSynCount_Result data-text="StreamSocket_GetTcpSynCount_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=533)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpSynCount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpSynCount_Response'>StreamSocket_GetTcpSynCount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpSynCount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpUserTimeout_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpUserTimeout_Result data-text="StreamSocket_GetTcpUserTimeout_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=592)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpUserTimeout_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpUserTimeout_Response'>StreamSocket_GetTcpUserTimeout_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpUserTimeout_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpWindowClamp_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpWindowClamp_Result data-text="StreamSocket_GetTcpWindowClamp_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=560)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpWindowClamp_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpWindowClamp_Response'>StreamSocket_GetTcpWindowClamp_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpWindowClamp_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_Listen_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_Listen_Result data-text="StreamSocket_Listen_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=459)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_Listen_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_Listen_Response'>StreamSocket_Listen_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_Listen_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpCongestion_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpCongestion_Result data-text="StreamSocket_SetTcpCongestion_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=581)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpCongestion_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpCongestion_Response'>StreamSocket_SetTcpCongestion_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpCongestion_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpCork_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpCork_Result data-text="StreamSocket_SetTcpCork_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=495)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpCork_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpCork_Response'>StreamSocket_SetTcpCork_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpCork_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpDeferAccept_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpDeferAccept_Result data-text="StreamSocket_SetTcpDeferAccept_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=549)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpDeferAccept_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpDeferAccept_Response'>StreamSocket_SetTcpDeferAccept_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpDeferAccept_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpKeepAliveCount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpKeepAliveCount_Result data-text="StreamSocket_SetTcpKeepAliveCount_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=522)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpKeepAliveCount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveCount_Response'>StreamSocket_SetTcpKeepAliveCount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpKeepAliveCount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpKeepAliveIdle_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpKeepAliveIdle_Result data-text="StreamSocket_SetTcpKeepAliveIdle_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=504)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpKeepAliveIdle_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveIdle_Response'>StreamSocket_SetTcpKeepAliveIdle_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpKeepAliveIdle_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpKeepAliveInterval_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpKeepAliveInterval_Result data-text="StreamSocket_SetTcpKeepAliveInterval_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=513)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpKeepAliveInterval_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveInterval_Response'>StreamSocket_SetTcpKeepAliveInterval_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpKeepAliveInterval_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpLinger_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpLinger_Result data-text="StreamSocket_SetTcpLinger_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=540)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpLinger_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpLinger_Response'>StreamSocket_SetTcpLinger_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpLinger_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpMaxSegment_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpMaxSegment_Result data-text="StreamSocket_SetTcpMaxSegment_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=486)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpMaxSegment_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpMaxSegment_Response'>StreamSocket_SetTcpMaxSegment_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpMaxSegment_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpNoDelay_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpNoDelay_Result data-text="StreamSocket_SetTcpNoDelay_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=477)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpNoDelay_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpNoDelay_Response'>StreamSocket_SetTcpNoDelay_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpNoDelay_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpQuickAck_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpQuickAck_Result data-text="StreamSocket_SetTcpQuickAck_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=572)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpQuickAck_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpQuickAck_Response'>StreamSocket_SetTcpQuickAck_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpQuickAck_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpSynCount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpSynCount_Result data-text="StreamSocket_SetTcpSynCount_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=531)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpSynCount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpSynCount_Response'>StreamSocket_SetTcpSynCount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpSynCount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpUserTimeout_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpUserTimeout_Result data-text="StreamSocket_SetTcpUserTimeout_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=590)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpUserTimeout_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpUserTimeout_Response'>StreamSocket_SetTcpUserTimeout_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpUserTimeout_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpWindowClamp_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpWindowClamp_Result data-text="StreamSocket_SetTcpWindowClamp_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=558)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpWindowClamp_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpWindowClamp_Response'>StreamSocket_SetTcpWindowClamp_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpWindowClamp_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### InterfaceFlags [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#InterfaceFlags}
Type: <code>uint16</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=757)*

<p>Bits representing the interface flags as returned by the SIOCGIFFLAGS ioctl
operation. These bitmasks are intended to track the C API definition. For
example, <code>InterfaceFlags.UP</code> corresponds to <code>IFF_UP</code>, etc.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InterfaceFlags.UP">
            <td>UP</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.BROADCAST">
            <td>BROADCAST</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.DEBUG">
            <td>DEBUG</td>
            <td>4</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.LOOPBACK">
            <td>LOOPBACK</td>
            <td>8</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.POINTTOPOINT">
            <td>POINTTOPOINT</td>
            <td>16</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.NOTRAILERS">
            <td>NOTRAILERS</td>
            <td>32</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.RUNNING">
            <td>RUNNING</td>
            <td>64</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.NOARP">
            <td>NOARP</td>
            <td>128</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.PROMISC">
            <td>PROMISC</td>
            <td>256</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.ALLMULTI">
            <td>ALLMULTI</td>
            <td>512</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.LEADER">
            <td>LEADER</td>
            <td>1024</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.FOLLOWER">
            <td>FOLLOWER</td>
            <td>2048</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.MULTICAST">
            <td>MULTICAST</td>
            <td>4096</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.PORTSEL">
            <td>PORTSEL</td>
            <td>8192</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.AUTOMEDIA">
            <td>AUTOMEDIA</td>
            <td>16384</td>
            <td>
</td>
        </tr><tr id="InterfaceFlags.DYNAMIC">
            <td>DYNAMIC</td>
            <td>32768</td>
            <td>
</td>
        </tr></table>

### RecvMsgFlags [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RecvMsgFlags}
Type: <code>uint16</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=369)*

<p>Flags controlling RecvMsg behavior.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RecvMsgFlags.PEEK">
            <td>PEEK</td>
            <td>2</td>
            <td><p>Returns data from the receive queue without removing from it.</p>
<p>Equivalent to <code>MSG_PEEK</code>.</p>

</td>
        </tr></table>

### SendMsgFlags [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SendMsgFlags}
Type: <code>uint16</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=377)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SendMsgFlags.RESERVED">
            <td>RESERVED</td>
            <td>32768</td>
            <td>
</td>
        </tr></table>

### ShutdownMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ShutdownMode}
Type: <code>uint16</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=13)*

<p>Socket shutdown mode.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ShutdownMode.READ">
            <td>READ</td>
            <td>1</td>
            <td><p>Shutdown socket read endpoint.</p>

</td>
        </tr><tr id="ShutdownMode.WRITE">
            <td>WRITE</td>
            <td>2</td>
            <td><p>Shutdown socket write endpoint.</p>

</td>
        </tr></table>





