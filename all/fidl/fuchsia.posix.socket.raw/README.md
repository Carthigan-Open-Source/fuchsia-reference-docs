<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.posix.socket.raw



## **PROTOCOLS**

## Provider {#Provider}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=32)*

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
        </tr><tr>
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#ProtocolAssociation'>ProtocolAssociation</a></code>
            </td>
        </tr></table>


#### Response {#Provider.Socket_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Provider_Socket_Result'>Provider_Socket_Result</a></code>
            </td>
        </tr></table>

## Socket {#Socket}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=61)*

<p>A raw network socket.</p>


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
        </tr></table>


#### Response {#Socket.AddIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_AddIpMembership_Result'>BaseSocket_AddIpMembership_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.AddIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_AddIpv6Membership_Result'>BaseSocket_AddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.Bind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_Bind_Result'>BaseSocket_Bind_Result</a></code>
            </td>
        </tr></table>

### Clone {#Socket.Clone}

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


#### Request {#Socket.Clone_Request}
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



### Close {#Socket.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#Socket.Close_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_Connect_Result'>BaseSocket_Connect_Result</a></code>
            </td>
        </tr></table>

### Describe {#Socket.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#Socket.Describe_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Disconnect {#Socket.Disconnect}

<p>Clears connection information from this socket.</p>


#### Request {#Socket.Disconnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.Disconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_Disconnect_Result'>BaseSocket_Disconnect_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.DropIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_DropIpMembership_Result'>BaseSocket_DropIpMembership_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.DropIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_DropIpv6Membership_Result'>BaseSocket_DropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### GetAcceptConn {#Socket.GetAcceptConn}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ACCEPTCONN</code>.</p>


#### Request {#Socket.GetAcceptConn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetAcceptConn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetAcceptConn_Result'>BaseSocket_GetAcceptConn_Result</a></code>
            </td>
        </tr></table>

### GetAttr {#Socket.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>


#### Request {#Socket.GetAttr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetAttr_Response}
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

### GetBindToDevice {#Socket.GetBindToDevice}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#Socket.GetBindToDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetBindToDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetBindToDevice_Result'>BaseSocket_GetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### GetBroadcast {#Socket.GetBroadcast}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>


#### Request {#Socket.GetBroadcast_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetBroadcast_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetBroadcast_Result'>BaseSocket_GetBroadcast_Result</a></code>
            </td>
        </tr></table>

### GetError {#Socket.GetError}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ERROR</code>.
Returns the last error if there is an error set on the socket.</p>


#### Request {#Socket.GetError_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetError_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetError_Result'>BaseSocket_GetError_Result</a></code>
            </td>
        </tr></table>

### GetInfo {#Socket.GetInfo}

<p>Retrieves creation information from the socket.</p>
<ul>
<li>response <code>domain</code> the socket's associated domain.</li>
<li>response <code>proto</code> the socket's associated protocol.</li>
</ul>


#### Request {#Socket.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Socket_GetInfo_Result'>Socket_GetInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpHeaderIncluded {#Socket.GetIpHeaderIncluded}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_HDRINCL</code>.</p>


#### Request {#Socket.GetIpHeaderIncluded_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpHeaderIncluded_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Socket_GetIpHeaderIncluded_Result'>Socket_GetIpHeaderIncluded_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastInterface {#Socket.GetIpMulticastInterface}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>


#### Request {#Socket.GetIpMulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpMulticastInterface_Result'>BaseSocket_GetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastLoopback {#Socket.GetIpMulticastLoopback}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>


#### Request {#Socket.GetIpMulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpMulticastLoopback_Result'>BaseSocket_GetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastTtl {#Socket.GetIpMulticastTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>


#### Request {#Socket.GetIpMulticastTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpMulticastTtl_Result'>BaseSocket_GetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpPacketInfo {#Socket.GetIpPacketInfo}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>


#### Request {#Socket.GetIpPacketInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpPacketInfo_Result'>BaseSocket_GetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpReceiveTypeOfService {#Socket.GetIpReceiveTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>


#### Request {#Socket.GetIpReceiveTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpReceiveTypeOfService_Result'>BaseSocket_GetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpTtl {#Socket.GetIpTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>


#### Request {#Socket.GetIpTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpTtl_Result'>BaseSocket_GetIpTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpTypeOfService {#Socket.GetIpTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>


#### Request {#Socket.GetIpTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpTypeOfService_Result'>BaseSocket_GetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastHops {#Socket.GetIpv6MulticastHops}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>


#### Request {#Socket.GetIpv6MulticastHops_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpv6MulticastHops_Result'>BaseSocket_GetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastInterface {#Socket.GetIpv6MulticastInterface}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>


#### Request {#Socket.GetIpv6MulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpv6MulticastInterface_Result'>BaseSocket_GetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastLoopback {#Socket.GetIpv6MulticastLoopback}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>


#### Request {#Socket.GetIpv6MulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpv6MulticastLoopback_Result'>BaseSocket_GetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpv6Only {#Socket.GetIpv6Only}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>


#### Request {#Socket.GetIpv6Only_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpv6Only_Result'>BaseSocket_GetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### GetIpv6ReceiveTrafficClass {#Socket.GetIpv6ReceiveTrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>


#### Request {#Socket.GetIpv6ReceiveTrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpv6ReceiveTrafficClass_Result'>BaseSocket_GetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetIpv6TrafficClass {#Socket.GetIpv6TrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code>.</p>


#### Request {#Socket.GetIpv6TrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetIpv6TrafficClass_Result'>BaseSocket_GetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetKeepAlive {#Socket.GetKeepAlive}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>


#### Request {#Socket.GetKeepAlive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetKeepAlive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetKeepAlive_Result'>BaseSocket_GetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### GetLinger {#Socket.GetLinger}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>


#### Request {#Socket.GetLinger_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetLinger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetLinger_Result'>BaseSocket_GetLinger_Result</a></code>
            </td>
        </tr></table>

### GetNoCheck {#Socket.GetNoCheck}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>


#### Request {#Socket.GetNoCheck_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetNoCheck_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetNoCheck_Result'>BaseSocket_GetNoCheck_Result</a></code>
            </td>
        </tr></table>

### GetOutOfBandInline {#Socket.GetOutOfBandInline}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>


#### Request {#Socket.GetOutOfBandInline_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetOutOfBandInline_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetOutOfBandInline_Result'>BaseSocket_GetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### GetPeerName {#Socket.GetPeerName}

<p>Retrieves the remote socket address.</p>


#### Request {#Socket.GetPeerName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetPeerName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetPeerName_Result'>BaseSocket_GetPeerName_Result</a></code>
            </td>
        </tr></table>

### GetReceiveBuffer {#Socket.GetReceiveBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>


#### Request {#Socket.GetReceiveBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetReceiveBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetReceiveBuffer_Result'>BaseSocket_GetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### GetReuseAddress {#Socket.GetReuseAddress}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>


#### Request {#Socket.GetReuseAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetReuseAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetReuseAddress_Result'>BaseSocket_GetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### GetReusePort {#Socket.GetReusePort}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>


#### Request {#Socket.GetReusePort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetReusePort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetReusePort_Result'>BaseSocket_GetReusePort_Result</a></code>
            </td>
        </tr></table>

### GetSendBuffer {#Socket.GetSendBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>


#### Request {#Socket.GetSendBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetSendBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetSendBuffer_Result'>BaseSocket_GetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### GetSockName {#Socket.GetSockName}

<p>Retrieves the local socket address.</p>


#### Request {#Socket.GetSockName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetSockName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetSockName_Result'>BaseSocket_GetSockName_Result</a></code>
            </td>
        </tr></table>

### GetTimestamp {#Socket.GetTimestamp}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>


#### Request {#Socket.GetTimestamp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.GetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_GetTimestamp_Result'>BaseSocket_GetTimestamp_Result</a></code>
            </td>
        </tr></table>

### NodeGetFlags {#Socket.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#Socket.NodeGetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.NodeGetFlags_Response}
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

### NodeSetFlags {#Socket.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#Socket.NodeSetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Socket.NodeSetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnOpen {#Socket.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>




#### Response {#Socket.OnOpen_Response}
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

### RecvMsg {#Socket.RecvMsg}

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


#### Request {#Socket.RecvMsg_Request}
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
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#RecvMsgFlags'>RecvMsgFlags</a></code>
            </td>
        </tr></table>


#### Response {#Socket.RecvMsg_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Socket_RecvMsg_Result'>Socket_RecvMsg_Result</a></code>
            </td>
        </tr></table>

### SendMsg {#Socket.SendMsg}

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


#### Request {#Socket.SendMsg_Request}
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
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#SendMsgFlags'>SendMsgFlags</a></code>
            </td>
        </tr></table>


#### Response {#Socket.SendMsg_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Socket_SendMsg_Result'>Socket_SendMsg_Result</a></code>
            </td>
        </tr></table>

### SetAttr {#Socket.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#Socket.SetAttr_Request}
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


#### Response {#Socket.SetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBindToDevice {#Socket.SetBindToDevice}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#Socket.SetBindToDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
        </tr></table>


#### Response {#Socket.SetBindToDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetBindToDevice_Result'>BaseSocket_SetBindToDevice_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetBroadcast_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetBroadcast_Result'>BaseSocket_SetBroadcast_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetIpHeaderIncluded_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Socket_SetIpHeaderIncluded_Result'>Socket_SetIpHeaderIncluded_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastInterface {#Socket.SetIpMulticastInterface}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>


#### Request {#Socket.SetIpMulticastInterface_Request}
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


#### Response {#Socket.SetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpMulticastInterface_Result'>BaseSocket_SetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpMulticastLoopback_Result'>BaseSocket_SetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpMulticastTtl_Result'>BaseSocket_SetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpPacketInfo_Result'>BaseSocket_SetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpReceiveTypeOfService_Result'>BaseSocket_SetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpTtl_Result'>BaseSocket_SetIpTtl_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpTypeOfService_Result'>BaseSocket_SetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpv6MulticastHops_Result'>BaseSocket_SetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastInterface {#Socket.SetIpv6MulticastInterface}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>


#### Request {#Socket.SetIpv6MulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#Socket.SetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpv6MulticastInterface_Result'>BaseSocket_SetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpv6MulticastLoopback_Result'>BaseSocket_SetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpv6Only_Result'>BaseSocket_SetIpv6Only_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpv6ReceiveTrafficClass_Result'>BaseSocket_SetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetIpv6TrafficClass_Result'>BaseSocket_SetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetKeepAlive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetKeepAlive_Result'>BaseSocket_SetKeepAlive_Result</a></code>
            </td>
        </tr></table>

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
        </tr><tr>
            <td><code>length_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Socket.SetLinger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetLinger_Result'>BaseSocket_SetLinger_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetNoCheck_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetNoCheck_Result'>BaseSocket_SetNoCheck_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetOutOfBandInline_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetOutOfBandInline_Result'>BaseSocket_SetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetReceiveBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetReceiveBuffer_Result'>BaseSocket_SetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetReuseAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetReuseAddress_Result'>BaseSocket_SetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### SetReusePort {#Socket.SetReusePort}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>


#### Request {#Socket.SetReusePort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Socket.SetReusePort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetReusePort_Result'>BaseSocket_SetReusePort_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.SetSendBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetSendBuffer_Result'>BaseSocket_SetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### SetTimestamp {#Socket.SetTimestamp}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>


#### Request {#Socket.SetTimestamp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Socket.SetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_SetTimestamp_Result'>BaseSocket_SetTimestamp_Result</a></code>
            </td>
        </tr></table>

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
        </tr></table>


#### Response {#Socket.Shutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_Shutdown_Result'>BaseSocket_Shutdown_Result</a></code>
            </td>
        </tr></table>

### Shutdown2 {#Socket.Shutdown2}

<p><b>DEPRECATED </b>- Use Shutdown instead</p>

#### Request {#Socket.Shutdown2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#Socket.Shutdown2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#BaseSocket_Shutdown2_Result'>BaseSocket_Shutdown2_Result</a></code>
            </td>
        </tr></table>

### Sync {#Socket.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#Socket.Sync_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Socket.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Empty  {#Empty data-text="Empty"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=10)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Provider_Socket_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Provider_Socket_Response data-text="Provider_Socket_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=37)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_Socket_Response.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#Socket'>Socket</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Socket_GetInfo_Response  {#Socket_GetInfo_Response data-text="Socket_GetInfo_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=111)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Socket_GetInfo_Response.domain">
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#Domain'>Domain</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Socket_GetInfo_Response.proto">
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#ProtocolAssociation'>ProtocolAssociation</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Socket_GetIpHeaderIncluded_Response  {#Socket_GetIpHeaderIncluded_Response data-text="Socket_GetIpHeaderIncluded_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=121)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Socket_GetIpHeaderIncluded_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Socket_RecvMsg_Response  {#Socket_RecvMsg_Response data-text="Socket_RecvMsg_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=82)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Socket_RecvMsg_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Socket_RecvMsg_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Socket_RecvMsg_Response.control">
            <td><code>control</code></td>
            <td>
                <code><a class='link' href='#RecvControlData'>RecvControlData</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Socket_RecvMsg_Response.truncated">
            <td><code>truncated</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Socket_SendMsg_Response  {#Socket_SendMsg_Response data-text="Socket_SendMsg_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=103)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Socket_SendMsg_Response.len">
            <td><code>len</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Socket_SetIpHeaderIncluded_Response  {#Socket_SetIpHeaderIncluded_Response data-text="Socket_SetIpHeaderIncluded_Response"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=119)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>





## **TABLES**

### RecvControlData  {#RecvControlData data-text="RecvControlData"}


*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=58)*

<p>Ancillary data for received raw packets.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### SendControlData  {#SendControlData data-text="SendControlData"}


*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=49)*

<p>Ancillary data for sending raw packets.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>



## **UNIONS**

### ProtocolAssociation [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ProtocolAssociation data-text="ProtocolAssociation"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=16)*

<p>The protocol a raw socket is associated with.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ProtocolAssociation.unassociated">
            <td><code>unassociated</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Indicates no association with any protocol.</p>
<p>The socket will not receive packets. Sent packets must include the
network header.</p>

</td>
        </tr><tr id="ProtocolAssociation.associated">
            <td><code>associated</code></td>
            <td>
                <code><a class='link' href='#Protocol'>Protocol</a></code>
            </td>
            <td><p>The associated protocol.</p>
<p>The socket may only send and receive network packets for the associated
protocol.</p>

</td>
        </tr></table>

### Provider_Socket_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Provider_Socket_Result data-text="Provider_Socket_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=37)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Provider_Socket_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_Socket_Response'>Provider_Socket_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Provider_Socket_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Socket_GetInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Socket_GetInfo_Result data-text="Socket_GetInfo_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=111)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Socket_GetInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_GetInfo_Response'>Socket_GetInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Socket_GetInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Socket_GetIpHeaderIncluded_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Socket_GetIpHeaderIncluded_Result data-text="Socket_GetIpHeaderIncluded_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=121)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Socket_GetIpHeaderIncluded_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_GetIpHeaderIncluded_Response'>Socket_GetIpHeaderIncluded_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Socket_GetIpHeaderIncluded_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Socket_RecvMsg_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Socket_RecvMsg_Result data-text="Socket_RecvMsg_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=82)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Socket_RecvMsg_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_RecvMsg_Response'>Socket_RecvMsg_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Socket_RecvMsg_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Socket_SendMsg_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Socket_SendMsg_Result data-text="Socket_SendMsg_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=103)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Socket_SendMsg_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_SendMsg_Response'>Socket_SendMsg_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Socket_SendMsg_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Socket_SetIpHeaderIncluded_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Socket_SetIpHeaderIncluded_Result data-text="Socket_SetIpHeaderIncluded_Result"}
*Defined in [fuchsia.posix.socket.raw/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=119)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Socket_SetIpHeaderIncluded_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Socket_SetIpHeaderIncluded_Response'>Socket_SetIpHeaderIncluded_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Socket_SetIpHeaderIncluded_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>







## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Protocol">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket.raw/socket.fidl;l=13">Protocol</a></td>
            <td>
                <code>uint8</code></td>
            <td><p>The protocol a raw socket may be associated with.</p>

</td>
        </tr></table>

