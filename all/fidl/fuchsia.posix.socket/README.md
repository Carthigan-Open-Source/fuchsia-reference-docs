[TOC]

# fuchsia.posix.socket


## **PROTOCOLS**

## BaseSocket {#BaseSocket}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=35)*

<p>A network socket.</p>
<p>Once a socket has been retrieved from a <code>Provider</code>, this interface is then used to further
configure and use the socket. This interface is essentially POSIX. Its implementation must
support Linux-specific arguments to {Get,Set}SockOpt.</p>
<p>All methods on this type are nonblocking; their exact behaviors match their Linux counterparts.</p>
<p><em>Warning:</em> This protocol is not yet ready for direct use by clients. Instead, clients should
use the BSD sockets API to interact with sockets. We plan to change this protocol substantially
and clients that couple directly to this protocol will make those changes more difficult.</p>

### AddIpMembership {#fuchsia.posix.socket/BaseSocket.AddIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_ADD_MEMBERSHIP</code></p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpMembership_Result'>BaseSocket_AddIpMembership_Result</a></code>
            </td>
        </tr></table>

### AddIpv6Membership {#fuchsia.posix.socket/BaseSocket.AddIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_ADD_MEMBERSHIP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpv6Membership_Result'>BaseSocket_AddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### Bind {#fuchsia.posix.socket/BaseSocket.Bind}

<p>Sets the local address used for the socket.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Bind_Result'>BaseSocket_Bind_Result</a></code>
            </td>
        </tr></table>

### Clone {#fuchsia.posix.socket/BaseSocket.Clone}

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

#### Request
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



### Close {#fuchsia.posix.socket/BaseSocket.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Connect {#fuchsia.posix.socket/BaseSocket.Connect}

<p>Initiates a connection to a remote address.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Connect_Result'>BaseSocket_Connect_Result</a></code>
            </td>
        </tr></table>

### Describe {#fuchsia.posix.socket/BaseSocket.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Disconnect {#fuchsia.posix.socket/BaseSocket.Disconnect}

<p>Clears connection information from this socket.</p>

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
                <code><a class='link' href='#BaseSocket_Disconnect_Result'>BaseSocket_Disconnect_Result</a></code>
            </td>
        </tr></table>

### DropIpMembership {#fuchsia.posix.socket/BaseSocket.DropIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_DROP_MEMBERSHIP</code></p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpMembership_Result'>BaseSocket_DropIpMembership_Result</a></code>
            </td>
        </tr></table>

### DropIpv6Membership {#fuchsia.posix.socket/BaseSocket.DropIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_DROP_MEMBERSHIP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpv6Membership_Result'>BaseSocket_DropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### GetAcceptConn {#fuchsia.posix.socket/BaseSocket.GetAcceptConn}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ACCEPTCONN</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetAcceptConn_Result'>BaseSocket_GetAcceptConn_Result</a></code>
            </td>
        </tr></table>

### GetAttr {#fuchsia.posix.socket/BaseSocket.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### GetBindToDevice {#fuchsia.posix.socket/BaseSocket.GetBindToDevice}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetBindToDevice_Result'>BaseSocket_GetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### GetBroadcast {#fuchsia.posix.socket/BaseSocket.GetBroadcast}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetBroadcast_Result'>BaseSocket_GetBroadcast_Result</a></code>
            </td>
        </tr></table>

### GetError {#fuchsia.posix.socket/BaseSocket.GetError}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ERROR</code>.
Returns the last error if there is an error set on the socket.</p>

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
                <code><a class='link' href='#BaseSocket_GetError_Result'>BaseSocket_GetError_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastInterface {#fuchsia.posix.socket/BaseSocket.GetIpMulticastInterface}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpMulticastInterface_Result'>BaseSocket_GetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastLoopback {#fuchsia.posix.socket/BaseSocket.GetIpMulticastLoopback}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpMulticastLoopback_Result'>BaseSocket_GetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastTtl {#fuchsia.posix.socket/BaseSocket.GetIpMulticastTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpMulticastTtl_Result'>BaseSocket_GetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpPacketInfo {#fuchsia.posix.socket/BaseSocket.GetIpPacketInfo}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpPacketInfo_Result'>BaseSocket_GetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpReceiveTypeOfService {#fuchsia.posix.socket/BaseSocket.GetIpReceiveTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpReceiveTypeOfService_Result'>BaseSocket_GetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpTtl {#fuchsia.posix.socket/BaseSocket.GetIpTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpTtl_Result'>BaseSocket_GetIpTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpTypeOfService {#fuchsia.posix.socket/BaseSocket.GetIpTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpTypeOfService_Result'>BaseSocket_GetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastHops {#fuchsia.posix.socket/BaseSocket.GetIpv6MulticastHops}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastHops_Result'>BaseSocket_GetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastInterface {#fuchsia.posix.socket/BaseSocket.GetIpv6MulticastInterface}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastInterface_Result'>BaseSocket_GetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastLoopback {#fuchsia.posix.socket/BaseSocket.GetIpv6MulticastLoopback}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastLoopback_Result'>BaseSocket_GetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpv6Only {#fuchsia.posix.socket/BaseSocket.GetIpv6Only}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6Only_Result'>BaseSocket_GetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### GetIpv6ReceiveTrafficClass {#fuchsia.posix.socket/BaseSocket.GetIpv6ReceiveTrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6ReceiveTrafficClass_Result'>BaseSocket_GetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetIpv6TrafficClass {#fuchsia.posix.socket/BaseSocket.GetIpv6TrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6TrafficClass_Result'>BaseSocket_GetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetKeepAlive {#fuchsia.posix.socket/BaseSocket.GetKeepAlive}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetKeepAlive_Result'>BaseSocket_GetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### GetLinger {#fuchsia.posix.socket/BaseSocket.GetLinger}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetLinger_Result'>BaseSocket_GetLinger_Result</a></code>
            </td>
        </tr></table>

### GetNoCheck {#fuchsia.posix.socket/BaseSocket.GetNoCheck}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetNoCheck_Result'>BaseSocket_GetNoCheck_Result</a></code>
            </td>
        </tr></table>

### GetOutOfBandInline {#fuchsia.posix.socket/BaseSocket.GetOutOfBandInline}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetOutOfBandInline_Result'>BaseSocket_GetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### GetPeerName {#fuchsia.posix.socket/BaseSocket.GetPeerName}

<p>Retrieves the remote socket address.</p>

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
                <code><a class='link' href='#BaseSocket_GetPeerName_Result'>BaseSocket_GetPeerName_Result</a></code>
            </td>
        </tr></table>

### GetReceiveBuffer {#fuchsia.posix.socket/BaseSocket.GetReceiveBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetReceiveBuffer_Result'>BaseSocket_GetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### GetReuseAddress {#fuchsia.posix.socket/BaseSocket.GetReuseAddress}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetReuseAddress_Result'>BaseSocket_GetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### GetReusePort {#fuchsia.posix.socket/BaseSocket.GetReusePort}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetReusePort_Result'>BaseSocket_GetReusePort_Result</a></code>
            </td>
        </tr></table>

### GetSendBuffer {#fuchsia.posix.socket/BaseSocket.GetSendBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetSendBuffer_Result'>BaseSocket_GetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### GetSockName {#fuchsia.posix.socket/BaseSocket.GetSockName}

<p>Retrieves the local socket address.</p>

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
                <code><a class='link' href='#BaseSocket_GetSockName_Result'>BaseSocket_GetSockName_Result</a></code>
            </td>
        </tr></table>

### GetSockOpt {#fuchsia.posix.socket/BaseSocket.GetSockOpt}

<p>Retrieves the value of a socket option.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>level</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr><tr>
            <td><code>optname</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSockOpt_Result'>BaseSocket_GetSockOpt_Result</a></code>
            </td>
        </tr></table>

### GetTimestamp {#fuchsia.posix.socket/BaseSocket.GetTimestamp}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetTimestamp_Result'>BaseSocket_GetTimestamp_Result</a></code>
            </td>
        </tr></table>

### NodeGetFlags {#fuchsia.posix.socket/BaseSocket.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### NodeSetFlags {#fuchsia.posix.socket/BaseSocket.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnOpen {#fuchsia.posix.socket/BaseSocket.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>



#### Response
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

### SetAttr {#fuchsia.posix.socket/BaseSocket.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBindToDevice {#fuchsia.posix.socket/BaseSocket.SetBindToDevice}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#interface_name'>interface_name</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBindToDevice_Result'>BaseSocket_SetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### SetBroadcast {#fuchsia.posix.socket/BaseSocket.SetBroadcast}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetBroadcast_Result'>BaseSocket_SetBroadcast_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastInterface {#fuchsia.posix.socket/BaseSocket.SetIpMulticastInterface}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastInterface_Result'>BaseSocket_SetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastLoopback {#fuchsia.posix.socket/BaseSocket.SetIpMulticastLoopback}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpMulticastLoopback_Result'>BaseSocket_SetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastTtl {#fuchsia.posix.socket/BaseSocket.SetIpMulticastTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastTtl_Result'>BaseSocket_SetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpPacketInfo {#fuchsia.posix.socket/BaseSocket.SetIpPacketInfo}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpPacketInfo_Result'>BaseSocket_SetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### SetIpReceiveTypeOfService {#fuchsia.posix.socket/BaseSocket.SetIpReceiveTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpReceiveTypeOfService_Result'>BaseSocket_SetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpTtl {#fuchsia.posix.socket/BaseSocket.SetIpTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTtl_Result'>BaseSocket_SetIpTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpTypeOfService {#fuchsia.posix.socket/BaseSocket.SetIpTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTypeOfService_Result'>BaseSocket_SetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastHops {#fuchsia.posix.socket/BaseSocket.SetIpv6MulticastHops}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastHops_Result'>BaseSocket_SetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastInterface {#fuchsia.posix.socket/BaseSocket.SetIpv6MulticastInterface}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastInterface_Result'>BaseSocket_SetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastLoopback {#fuchsia.posix.socket/BaseSocket.SetIpv6MulticastLoopback}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastLoopback_Result'>BaseSocket_SetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpv6Only {#fuchsia.posix.socket/BaseSocket.SetIpv6Only}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpv6Only_Result'>BaseSocket_SetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### SetIpv6ReceiveTrafficClass {#fuchsia.posix.socket/BaseSocket.SetIpv6ReceiveTrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpv6ReceiveTrafficClass_Result'>BaseSocket_SetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetIpv6TrafficClass {#fuchsia.posix.socket/BaseSocket.SetIpv6TrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code></p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6TrafficClass_Result'>BaseSocket_SetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetKeepAlive {#fuchsia.posix.socket/BaseSocket.SetKeepAlive}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetKeepAlive_Result'>BaseSocket_SetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### SetLinger {#fuchsia.posix.socket/BaseSocket.SetLinger}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetLinger_Result'>BaseSocket_SetLinger_Result</a></code>
            </td>
        </tr></table>

### SetNoCheck {#fuchsia.posix.socket/BaseSocket.SetNoCheck}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetNoCheck_Result'>BaseSocket_SetNoCheck_Result</a></code>
            </td>
        </tr></table>

### SetOutOfBandInline {#fuchsia.posix.socket/BaseSocket.SetOutOfBandInline}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetOutOfBandInline_Result'>BaseSocket_SetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### SetReceiveBuffer {#fuchsia.posix.socket/BaseSocket.SetReceiveBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReceiveBuffer_Result'>BaseSocket_SetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### SetReuseAddress {#fuchsia.posix.socket/BaseSocket.SetReuseAddress}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetReuseAddress_Result'>BaseSocket_SetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### SetReusePort {#fuchsia.posix.socket/BaseSocket.SetReusePort}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetReusePort_Result'>BaseSocket_SetReusePort_Result</a></code>
            </td>
        </tr></table>

### SetSendBuffer {#fuchsia.posix.socket/BaseSocket.SetSendBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSendBuffer_Result'>BaseSocket_SetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### SetSockOpt {#fuchsia.posix.socket/BaseSocket.SetSockOpt}

<p>Sets the value of a socket option.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>level</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr><tr>
            <td><code>optname</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr><tr>
            <td><code>optval</code></td>
            <td>
                <code><a class='link' href='#sockopt'>sockopt</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSockOpt_Result'>BaseSocket_SetSockOpt_Result</a></code>
            </td>
        </tr></table>

### SetTimestamp {#fuchsia.posix.socket/BaseSocket.SetTimestamp}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetTimestamp_Result'>BaseSocket_SetTimestamp_Result</a></code>
            </td>
        </tr></table>

### Sync {#fuchsia.posix.socket/BaseSocket.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## DatagramSocket {#DatagramSocket}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=286)*

<p>A datagram socket.</p>
<p>This type's <a class='link' href='../fuchsia.io.Node/'>fuchsia.io.Node</a>/<a class='link' href='../fuchsia.io.Node/#Describe'>Describe</a> method returns an eventpair which is used to signal
additional information about the state of the socket such as readiness or shutdown-ness.</p>
<p>All methods on this type are nonblocking; their exact behaviors match their Linux counterparts.</p>

### AddIpMembership {#fuchsia.posix.socket/DatagramSocket.AddIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_ADD_MEMBERSHIP</code></p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpMembership_Result'>BaseSocket_AddIpMembership_Result</a></code>
            </td>
        </tr></table>

### AddIpv6Membership {#fuchsia.posix.socket/DatagramSocket.AddIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_ADD_MEMBERSHIP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpv6Membership_Result'>BaseSocket_AddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### Bind {#fuchsia.posix.socket/DatagramSocket.Bind}

<p>Sets the local address used for the socket.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Bind_Result'>BaseSocket_Bind_Result</a></code>
            </td>
        </tr></table>

### Clone {#fuchsia.posix.socket/DatagramSocket.Clone}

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

#### Request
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



### Close {#fuchsia.posix.socket/DatagramSocket.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Connect {#fuchsia.posix.socket/DatagramSocket.Connect}

<p>Initiates a connection to a remote address.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Connect_Result'>BaseSocket_Connect_Result</a></code>
            </td>
        </tr></table>

### Describe {#fuchsia.posix.socket/DatagramSocket.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Disconnect {#fuchsia.posix.socket/DatagramSocket.Disconnect}

<p>Clears connection information from this socket.</p>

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
                <code><a class='link' href='#BaseSocket_Disconnect_Result'>BaseSocket_Disconnect_Result</a></code>
            </td>
        </tr></table>

### DropIpMembership {#fuchsia.posix.socket/DatagramSocket.DropIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_DROP_MEMBERSHIP</code></p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpMembership_Result'>BaseSocket_DropIpMembership_Result</a></code>
            </td>
        </tr></table>

### DropIpv6Membership {#fuchsia.posix.socket/DatagramSocket.DropIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_DROP_MEMBERSHIP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpv6Membership_Result'>BaseSocket_DropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### GetAcceptConn {#fuchsia.posix.socket/DatagramSocket.GetAcceptConn}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ACCEPTCONN</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetAcceptConn_Result'>BaseSocket_GetAcceptConn_Result</a></code>
            </td>
        </tr></table>

### GetAttr {#fuchsia.posix.socket/DatagramSocket.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### GetBindToDevice {#fuchsia.posix.socket/DatagramSocket.GetBindToDevice}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetBindToDevice_Result'>BaseSocket_GetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### GetBroadcast {#fuchsia.posix.socket/DatagramSocket.GetBroadcast}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetBroadcast_Result'>BaseSocket_GetBroadcast_Result</a></code>
            </td>
        </tr></table>

### GetError {#fuchsia.posix.socket/DatagramSocket.GetError}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ERROR</code>.
Returns the last error if there is an error set on the socket.</p>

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
                <code><a class='link' href='#BaseSocket_GetError_Result'>BaseSocket_GetError_Result</a></code>
            </td>
        </tr></table>

### GetInfo {#fuchsia.posix.socket/DatagramSocket.GetInfo}

<p>Retrieves creation information from the socket.</p>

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
                <code><a class='link' href='#DatagramSocket_GetInfo_Result'>DatagramSocket_GetInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastInterface {#fuchsia.posix.socket/DatagramSocket.GetIpMulticastInterface}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpMulticastInterface_Result'>BaseSocket_GetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastLoopback {#fuchsia.posix.socket/DatagramSocket.GetIpMulticastLoopback}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpMulticastLoopback_Result'>BaseSocket_GetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastTtl {#fuchsia.posix.socket/DatagramSocket.GetIpMulticastTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpMulticastTtl_Result'>BaseSocket_GetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpPacketInfo {#fuchsia.posix.socket/DatagramSocket.GetIpPacketInfo}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpPacketInfo_Result'>BaseSocket_GetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpReceiveTypeOfService {#fuchsia.posix.socket/DatagramSocket.GetIpReceiveTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpReceiveTypeOfService_Result'>BaseSocket_GetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpTtl {#fuchsia.posix.socket/DatagramSocket.GetIpTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpTtl_Result'>BaseSocket_GetIpTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpTypeOfService {#fuchsia.posix.socket/DatagramSocket.GetIpTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpTypeOfService_Result'>BaseSocket_GetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastHops {#fuchsia.posix.socket/DatagramSocket.GetIpv6MulticastHops}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastHops_Result'>BaseSocket_GetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastInterface {#fuchsia.posix.socket/DatagramSocket.GetIpv6MulticastInterface}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastInterface_Result'>BaseSocket_GetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastLoopback {#fuchsia.posix.socket/DatagramSocket.GetIpv6MulticastLoopback}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastLoopback_Result'>BaseSocket_GetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpv6Only {#fuchsia.posix.socket/DatagramSocket.GetIpv6Only}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6Only_Result'>BaseSocket_GetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### GetIpv6ReceiveTrafficClass {#fuchsia.posix.socket/DatagramSocket.GetIpv6ReceiveTrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6ReceiveTrafficClass_Result'>BaseSocket_GetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetIpv6TrafficClass {#fuchsia.posix.socket/DatagramSocket.GetIpv6TrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6TrafficClass_Result'>BaseSocket_GetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetKeepAlive {#fuchsia.posix.socket/DatagramSocket.GetKeepAlive}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetKeepAlive_Result'>BaseSocket_GetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### GetLinger {#fuchsia.posix.socket/DatagramSocket.GetLinger}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetLinger_Result'>BaseSocket_GetLinger_Result</a></code>
            </td>
        </tr></table>

### GetNoCheck {#fuchsia.posix.socket/DatagramSocket.GetNoCheck}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetNoCheck_Result'>BaseSocket_GetNoCheck_Result</a></code>
            </td>
        </tr></table>

### GetOutOfBandInline {#fuchsia.posix.socket/DatagramSocket.GetOutOfBandInline}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetOutOfBandInline_Result'>BaseSocket_GetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### GetPeerName {#fuchsia.posix.socket/DatagramSocket.GetPeerName}

<p>Retrieves the remote socket address.</p>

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
                <code><a class='link' href='#BaseSocket_GetPeerName_Result'>BaseSocket_GetPeerName_Result</a></code>
            </td>
        </tr></table>

### GetReceiveBuffer {#fuchsia.posix.socket/DatagramSocket.GetReceiveBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetReceiveBuffer_Result'>BaseSocket_GetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### GetReuseAddress {#fuchsia.posix.socket/DatagramSocket.GetReuseAddress}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetReuseAddress_Result'>BaseSocket_GetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### GetReusePort {#fuchsia.posix.socket/DatagramSocket.GetReusePort}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetReusePort_Result'>BaseSocket_GetReusePort_Result</a></code>
            </td>
        </tr></table>

### GetSendBuffer {#fuchsia.posix.socket/DatagramSocket.GetSendBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetSendBuffer_Result'>BaseSocket_GetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### GetSockName {#fuchsia.posix.socket/DatagramSocket.GetSockName}

<p>Retrieves the local socket address.</p>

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
                <code><a class='link' href='#BaseSocket_GetSockName_Result'>BaseSocket_GetSockName_Result</a></code>
            </td>
        </tr></table>

### GetSockOpt {#fuchsia.posix.socket/DatagramSocket.GetSockOpt}

<p>Retrieves the value of a socket option.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>level</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr><tr>
            <td><code>optname</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSockOpt_Result'>BaseSocket_GetSockOpt_Result</a></code>
            </td>
        </tr></table>

### GetTimestamp {#fuchsia.posix.socket/DatagramSocket.GetTimestamp}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetTimestamp_Result'>BaseSocket_GetTimestamp_Result</a></code>
            </td>
        </tr></table>

### NodeGetFlags {#fuchsia.posix.socket/DatagramSocket.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### NodeSetFlags {#fuchsia.posix.socket/DatagramSocket.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnOpen {#fuchsia.posix.socket/DatagramSocket.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>



#### Response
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

### RecvMsg {#fuchsia.posix.socket/DatagramSocket.RecvMsg}

<p>Receives a message from the socket.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_RecvMsg_Result'>DatagramSocket_RecvMsg_Result</a></code>
            </td>
        </tr></table>

### SendMsg {#fuchsia.posix.socket/DatagramSocket.SendMsg}

<p>Sends a message on the socket.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_SendMsg_Result'>DatagramSocket_SendMsg_Result</a></code>
            </td>
        </tr></table>

### SetAttr {#fuchsia.posix.socket/DatagramSocket.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBindToDevice {#fuchsia.posix.socket/DatagramSocket.SetBindToDevice}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#interface_name'>interface_name</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBindToDevice_Result'>BaseSocket_SetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### SetBroadcast {#fuchsia.posix.socket/DatagramSocket.SetBroadcast}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetBroadcast_Result'>BaseSocket_SetBroadcast_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastInterface {#fuchsia.posix.socket/DatagramSocket.SetIpMulticastInterface}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastInterface_Result'>BaseSocket_SetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastLoopback {#fuchsia.posix.socket/DatagramSocket.SetIpMulticastLoopback}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpMulticastLoopback_Result'>BaseSocket_SetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastTtl {#fuchsia.posix.socket/DatagramSocket.SetIpMulticastTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastTtl_Result'>BaseSocket_SetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpPacketInfo {#fuchsia.posix.socket/DatagramSocket.SetIpPacketInfo}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpPacketInfo_Result'>BaseSocket_SetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### SetIpReceiveTypeOfService {#fuchsia.posix.socket/DatagramSocket.SetIpReceiveTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpReceiveTypeOfService_Result'>BaseSocket_SetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpTtl {#fuchsia.posix.socket/DatagramSocket.SetIpTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTtl_Result'>BaseSocket_SetIpTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpTypeOfService {#fuchsia.posix.socket/DatagramSocket.SetIpTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTypeOfService_Result'>BaseSocket_SetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastHops {#fuchsia.posix.socket/DatagramSocket.SetIpv6MulticastHops}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastHops_Result'>BaseSocket_SetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastInterface {#fuchsia.posix.socket/DatagramSocket.SetIpv6MulticastInterface}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastInterface_Result'>BaseSocket_SetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastLoopback {#fuchsia.posix.socket/DatagramSocket.SetIpv6MulticastLoopback}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastLoopback_Result'>BaseSocket_SetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpv6Only {#fuchsia.posix.socket/DatagramSocket.SetIpv6Only}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpv6Only_Result'>BaseSocket_SetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### SetIpv6ReceiveTrafficClass {#fuchsia.posix.socket/DatagramSocket.SetIpv6ReceiveTrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpv6ReceiveTrafficClass_Result'>BaseSocket_SetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetIpv6TrafficClass {#fuchsia.posix.socket/DatagramSocket.SetIpv6TrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code></p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6TrafficClass_Result'>BaseSocket_SetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetKeepAlive {#fuchsia.posix.socket/DatagramSocket.SetKeepAlive}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetKeepAlive_Result'>BaseSocket_SetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### SetLinger {#fuchsia.posix.socket/DatagramSocket.SetLinger}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetLinger_Result'>BaseSocket_SetLinger_Result</a></code>
            </td>
        </tr></table>

### SetNoCheck {#fuchsia.posix.socket/DatagramSocket.SetNoCheck}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetNoCheck_Result'>BaseSocket_SetNoCheck_Result</a></code>
            </td>
        </tr></table>

### SetOutOfBandInline {#fuchsia.posix.socket/DatagramSocket.SetOutOfBandInline}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetOutOfBandInline_Result'>BaseSocket_SetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### SetReceiveBuffer {#fuchsia.posix.socket/DatagramSocket.SetReceiveBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReceiveBuffer_Result'>BaseSocket_SetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### SetReuseAddress {#fuchsia.posix.socket/DatagramSocket.SetReuseAddress}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetReuseAddress_Result'>BaseSocket_SetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### SetReusePort {#fuchsia.posix.socket/DatagramSocket.SetReusePort}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetReusePort_Result'>BaseSocket_SetReusePort_Result</a></code>
            </td>
        </tr></table>

### SetSendBuffer {#fuchsia.posix.socket/DatagramSocket.SetSendBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSendBuffer_Result'>BaseSocket_SetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### SetSockOpt {#fuchsia.posix.socket/DatagramSocket.SetSockOpt}

<p>Sets the value of a socket option.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>level</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr><tr>
            <td><code>optname</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr><tr>
            <td><code>optval</code></td>
            <td>
                <code><a class='link' href='#sockopt'>sockopt</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSockOpt_Result'>BaseSocket_SetSockOpt_Result</a></code>
            </td>
        </tr></table>

### SetTimestamp {#fuchsia.posix.socket/DatagramSocket.SetTimestamp}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetTimestamp_Result'>BaseSocket_SetTimestamp_Result</a></code>
            </td>
        </tr></table>

### Shutdown {#fuchsia.posix.socket/DatagramSocket.Shutdown}

<p>Shuts down part of the socket.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_Shutdown_Result'>DatagramSocket_Shutdown_Result</a></code>
            </td>
        </tr></table>

### Sync {#fuchsia.posix.socket/DatagramSocket.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Provider {#Provider}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=556)*

<p>Provider implements the POSIX sockets API.</p>

### DatagramSocket {#fuchsia.posix.socket/Provider.DatagramSocket}

<p>Requests a datagram socket with the specified parameters.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Provider_DatagramSocket_Result'>Provider_DatagramSocket_Result</a></code>
            </td>
        </tr></table>

### GetInterfaceAddresses {#fuchsia.posix.socket/Provider.GetInterfaceAddresses}

<p>Requests a list of <a class='link' href='#fuchsia.posix.socket.InterfaceAddresses'>fuchsia.posix.socket.InterfaceAddresses</a>
describing the network interfaces on the system.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interfaces</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InterfaceAddresses'>InterfaceAddresses</a>&gt;</code>
            </td>
        </tr></table>

### InterfaceIndexToName {#fuchsia.posix.socket/Provider.InterfaceIndexToName}

<p>Looks up an interface by its index and returns its name. Returns <code>ZX_ERR_NOT_FOUND</code> if the
specified index doesn't exist.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceIndexToName_Result'>Provider_InterfaceIndexToName_Result</a></code>
            </td>
        </tr></table>

### InterfaceNameToFlags {#fuchsia.posix.socket/Provider.InterfaceNameToFlags}

<p>Looks up an interface by its name and returns its flags. Returns <code>ZX_ERR_NOT_FOUND</code> if the
specified name doesn't exist.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#interface_name'>interface_name</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceNameToFlags_Result'>Provider_InterfaceNameToFlags_Result</a></code>
            </td>
        </tr></table>

### InterfaceNameToIndex {#fuchsia.posix.socket/Provider.InterfaceNameToIndex}

<p>Looks up an interface by its name and returns its index. Returns <code>ZX_ERR_NOT_FOUND</code> if the
specified name doesn't exist.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#interface_name'>interface_name</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceNameToIndex_Result'>Provider_InterfaceNameToIndex_Result</a></code>
            </td>
        </tr></table>

### StreamSocket {#fuchsia.posix.socket/Provider.StreamSocket}

<p>Requests a stream socket with the specified parameters.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Provider_StreamSocket_Result'>Provider_StreamSocket_Result</a></code>
            </td>
        </tr></table>

## StreamSocket {#StreamSocket}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=309)*

<p>A stream socket.</p>
<p>This type's <a class='link' href='../fuchsia.io.Node/'>fuchsia.io.Node</a>/<a class='link' href='../fuchsia.io.Node/#Describe'>Describe</a> method returns a socket which is used to transfer data
to and from the caller. Signals are used to communicate additional information about the state
of the socket such as connectedness and the presence of incoming connections in the case of a
listening socket.</p>
<p>All methods on this type are nonblocking; their exact behaviors match their Linux counterparts.</p>

### Accept {#fuchsia.posix.socket/StreamSocket.Accept}

<p>Accepts a buffered incoming connection.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>want_addr</code></td>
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
                <code><a class='link' href='#StreamSocket_Accept_Result'>StreamSocket_Accept_Result</a></code>
            </td>
        </tr></table>

### AddIpMembership {#fuchsia.posix.socket/StreamSocket.AddIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_ADD_MEMBERSHIP</code></p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpMembership_Result'>BaseSocket_AddIpMembership_Result</a></code>
            </td>
        </tr></table>

### AddIpv6Membership {#fuchsia.posix.socket/StreamSocket.AddIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_ADD_MEMBERSHIP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpv6Membership_Result'>BaseSocket_AddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### Bind {#fuchsia.posix.socket/StreamSocket.Bind}

<p>Sets the local address used for the socket.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Bind_Result'>BaseSocket_Bind_Result</a></code>
            </td>
        </tr></table>

### Clone {#fuchsia.posix.socket/StreamSocket.Clone}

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

#### Request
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



### Close {#fuchsia.posix.socket/StreamSocket.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Connect {#fuchsia.posix.socket/StreamSocket.Connect}

<p>Initiates a connection to a remote address.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Connect_Result'>BaseSocket_Connect_Result</a></code>
            </td>
        </tr></table>

### Describe {#fuchsia.posix.socket/StreamSocket.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Disconnect {#fuchsia.posix.socket/StreamSocket.Disconnect}

<p>Clears connection information from this socket.</p>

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
                <code><a class='link' href='#BaseSocket_Disconnect_Result'>BaseSocket_Disconnect_Result</a></code>
            </td>
        </tr></table>

### DropIpMembership {#fuchsia.posix.socket/StreamSocket.DropIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_DROP_MEMBERSHIP</code></p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpMembership_Result'>BaseSocket_DropIpMembership_Result</a></code>
            </td>
        </tr></table>

### DropIpv6Membership {#fuchsia.posix.socket/StreamSocket.DropIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_DROP_MEMBERSHIP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpv6Membership_Result'>BaseSocket_DropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### GetAcceptConn {#fuchsia.posix.socket/StreamSocket.GetAcceptConn}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ACCEPTCONN</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetAcceptConn_Result'>BaseSocket_GetAcceptConn_Result</a></code>
            </td>
        </tr></table>

### GetAttr {#fuchsia.posix.socket/StreamSocket.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### GetBindToDevice {#fuchsia.posix.socket/StreamSocket.GetBindToDevice}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetBindToDevice_Result'>BaseSocket_GetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### GetBroadcast {#fuchsia.posix.socket/StreamSocket.GetBroadcast}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetBroadcast_Result'>BaseSocket_GetBroadcast_Result</a></code>
            </td>
        </tr></table>

### GetError {#fuchsia.posix.socket/StreamSocket.GetError}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ERROR</code>.
Returns the last error if there is an error set on the socket.</p>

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
                <code><a class='link' href='#BaseSocket_GetError_Result'>BaseSocket_GetError_Result</a></code>
            </td>
        </tr></table>

### GetInfo {#fuchsia.posix.socket/StreamSocket.GetInfo}

<p>Retrieves creation information from the socket.</p>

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
                <code><a class='link' href='#StreamSocket_GetInfo_Result'>StreamSocket_GetInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastInterface {#fuchsia.posix.socket/StreamSocket.GetIpMulticastInterface}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpMulticastInterface_Result'>BaseSocket_GetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastLoopback {#fuchsia.posix.socket/StreamSocket.GetIpMulticastLoopback}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpMulticastLoopback_Result'>BaseSocket_GetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastTtl {#fuchsia.posix.socket/StreamSocket.GetIpMulticastTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpMulticastTtl_Result'>BaseSocket_GetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpPacketInfo {#fuchsia.posix.socket/StreamSocket.GetIpPacketInfo}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpPacketInfo_Result'>BaseSocket_GetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpReceiveTypeOfService {#fuchsia.posix.socket/StreamSocket.GetIpReceiveTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpReceiveTypeOfService_Result'>BaseSocket_GetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpTtl {#fuchsia.posix.socket/StreamSocket.GetIpTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpTtl_Result'>BaseSocket_GetIpTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpTypeOfService {#fuchsia.posix.socket/StreamSocket.GetIpTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpTypeOfService_Result'>BaseSocket_GetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastHops {#fuchsia.posix.socket/StreamSocket.GetIpv6MulticastHops}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastHops_Result'>BaseSocket_GetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastInterface {#fuchsia.posix.socket/StreamSocket.GetIpv6MulticastInterface}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastInterface_Result'>BaseSocket_GetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastLoopback {#fuchsia.posix.socket/StreamSocket.GetIpv6MulticastLoopback}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastLoopback_Result'>BaseSocket_GetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpv6Only {#fuchsia.posix.socket/StreamSocket.GetIpv6Only}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6Only_Result'>BaseSocket_GetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### GetIpv6ReceiveTrafficClass {#fuchsia.posix.socket/StreamSocket.GetIpv6ReceiveTrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6ReceiveTrafficClass_Result'>BaseSocket_GetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetIpv6TrafficClass {#fuchsia.posix.socket/StreamSocket.GetIpv6TrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetIpv6TrafficClass_Result'>BaseSocket_GetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetKeepAlive {#fuchsia.posix.socket/StreamSocket.GetKeepAlive}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetKeepAlive_Result'>BaseSocket_GetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### GetLinger {#fuchsia.posix.socket/StreamSocket.GetLinger}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetLinger_Result'>BaseSocket_GetLinger_Result</a></code>
            </td>
        </tr></table>

### GetNoCheck {#fuchsia.posix.socket/StreamSocket.GetNoCheck}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetNoCheck_Result'>BaseSocket_GetNoCheck_Result</a></code>
            </td>
        </tr></table>

### GetOutOfBandInline {#fuchsia.posix.socket/StreamSocket.GetOutOfBandInline}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetOutOfBandInline_Result'>BaseSocket_GetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### GetPeerName {#fuchsia.posix.socket/StreamSocket.GetPeerName}

<p>Retrieves the remote socket address.</p>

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
                <code><a class='link' href='#BaseSocket_GetPeerName_Result'>BaseSocket_GetPeerName_Result</a></code>
            </td>
        </tr></table>

### GetReceiveBuffer {#fuchsia.posix.socket/StreamSocket.GetReceiveBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetReceiveBuffer_Result'>BaseSocket_GetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### GetReuseAddress {#fuchsia.posix.socket/StreamSocket.GetReuseAddress}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetReuseAddress_Result'>BaseSocket_GetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### GetReusePort {#fuchsia.posix.socket/StreamSocket.GetReusePort}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetReusePort_Result'>BaseSocket_GetReusePort_Result</a></code>
            </td>
        </tr></table>

### GetSendBuffer {#fuchsia.posix.socket/StreamSocket.GetSendBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetSendBuffer_Result'>BaseSocket_GetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### GetSockName {#fuchsia.posix.socket/StreamSocket.GetSockName}

<p>Retrieves the local socket address.</p>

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
                <code><a class='link' href='#BaseSocket_GetSockName_Result'>BaseSocket_GetSockName_Result</a></code>
            </td>
        </tr></table>

### GetSockOpt {#fuchsia.posix.socket/StreamSocket.GetSockOpt}

<p>Retrieves the value of a socket option.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>level</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr><tr>
            <td><code>optname</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSockOpt_Result'>BaseSocket_GetSockOpt_Result</a></code>
            </td>
        </tr></table>

### GetTcpCongestion {#fuchsia.posix.socket/StreamSocket.GetTcpCongestion}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_CONGESTION</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpCongestion_Result'>StreamSocket_GetTcpCongestion_Result</a></code>
            </td>
        </tr></table>

### GetTcpCork {#fuchsia.posix.socket/StreamSocket.GetTcpCork}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_CORK</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpCork_Result'>StreamSocket_GetTcpCork_Result</a></code>
            </td>
        </tr></table>

### GetTcpDeferAccept {#fuchsia.posix.socket/StreamSocket.GetTcpDeferAccept}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_DEFER_ACCEPT</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpDeferAccept_Result'>StreamSocket_GetTcpDeferAccept_Result</a></code>
            </td>
        </tr></table>

### GetTcpInfo {#fuchsia.posix.socket/StreamSocket.GetTcpInfo}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_INFO</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpInfo_Result'>StreamSocket_GetTcpInfo_Result</a></code>
            </td>
        </tr></table>

### GetTcpKeepAliveCount {#fuchsia.posix.socket/StreamSocket.GetTcpKeepAliveCount}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_KEEPCNT</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveCount_Result'>StreamSocket_GetTcpKeepAliveCount_Result</a></code>
            </td>
        </tr></table>

### GetTcpKeepAliveIdle {#fuchsia.posix.socket/StreamSocket.GetTcpKeepAliveIdle}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_KEEPIDLE</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveIdle_Result'>StreamSocket_GetTcpKeepAliveIdle_Result</a></code>
            </td>
        </tr></table>

### GetTcpKeepAliveInterval {#fuchsia.posix.socket/StreamSocket.GetTcpKeepAliveInterval}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_KEEPINTVL</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveInterval_Result'>StreamSocket_GetTcpKeepAliveInterval_Result</a></code>
            </td>
        </tr></table>

### GetTcpLinger {#fuchsia.posix.socket/StreamSocket.GetTcpLinger}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_LINGER2</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpLinger_Result'>StreamSocket_GetTcpLinger_Result</a></code>
            </td>
        </tr></table>

### GetTcpMaxSegment {#fuchsia.posix.socket/StreamSocket.GetTcpMaxSegment}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_MAXSEG</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpMaxSegment_Result'>StreamSocket_GetTcpMaxSegment_Result</a></code>
            </td>
        </tr></table>

### GetTcpNoDelay {#fuchsia.posix.socket/StreamSocket.GetTcpNoDelay}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_NODELAY</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpNoDelay_Result'>StreamSocket_GetTcpNoDelay_Result</a></code>
            </td>
        </tr></table>

### GetTcpQuickAck {#fuchsia.posix.socket/StreamSocket.GetTcpQuickAck}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_QUICKACK</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpQuickAck_Result'>StreamSocket_GetTcpQuickAck_Result</a></code>
            </td>
        </tr></table>

### GetTcpSynCount {#fuchsia.posix.socket/StreamSocket.GetTcpSynCount}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_SYNCNT</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpSynCount_Result'>StreamSocket_GetTcpSynCount_Result</a></code>
            </td>
        </tr></table>

### GetTcpUserTimeout {#fuchsia.posix.socket/StreamSocket.GetTcpUserTimeout}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_USER_TIMEOUT</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpUserTimeout_Result'>StreamSocket_GetTcpUserTimeout_Result</a></code>
            </td>
        </tr></table>

### GetTcpWindowClamp {#fuchsia.posix.socket/StreamSocket.GetTcpWindowClamp}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_WINDOW_CLAMP</code>.</p>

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
                <code><a class='link' href='#StreamSocket_GetTcpWindowClamp_Result'>StreamSocket_GetTcpWindowClamp_Result</a></code>
            </td>
        </tr></table>

### GetTimestamp {#fuchsia.posix.socket/StreamSocket.GetTimestamp}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>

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
                <code><a class='link' href='#BaseSocket_GetTimestamp_Result'>BaseSocket_GetTimestamp_Result</a></code>
            </td>
        </tr></table>

### Listen {#fuchsia.posix.socket/StreamSocket.Listen}

<p>Begins listening for new incoming connections. At most <code>backlog</code> connections will be
buffered.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>backlog</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_Listen_Result'>StreamSocket_Listen_Result</a></code>
            </td>
        </tr></table>

### NodeGetFlags {#fuchsia.posix.socket/StreamSocket.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### NodeSetFlags {#fuchsia.posix.socket/StreamSocket.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnOpen {#fuchsia.posix.socket/StreamSocket.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>



#### Response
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

### SetAttr {#fuchsia.posix.socket/StreamSocket.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBindToDevice {#fuchsia.posix.socket/StreamSocket.SetBindToDevice}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#interface_name'>interface_name</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBindToDevice_Result'>BaseSocket_SetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### SetBroadcast {#fuchsia.posix.socket/StreamSocket.SetBroadcast}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetBroadcast_Result'>BaseSocket_SetBroadcast_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastInterface {#fuchsia.posix.socket/StreamSocket.SetIpMulticastInterface}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastInterface_Result'>BaseSocket_SetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastLoopback {#fuchsia.posix.socket/StreamSocket.SetIpMulticastLoopback}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpMulticastLoopback_Result'>BaseSocket_SetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastTtl {#fuchsia.posix.socket/StreamSocket.SetIpMulticastTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastTtl_Result'>BaseSocket_SetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpPacketInfo {#fuchsia.posix.socket/StreamSocket.SetIpPacketInfo}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpPacketInfo_Result'>BaseSocket_SetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### SetIpReceiveTypeOfService {#fuchsia.posix.socket/StreamSocket.SetIpReceiveTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpReceiveTypeOfService_Result'>BaseSocket_SetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpTtl {#fuchsia.posix.socket/StreamSocket.SetIpTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTtl_Result'>BaseSocket_SetIpTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpTypeOfService {#fuchsia.posix.socket/StreamSocket.SetIpTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTypeOfService_Result'>BaseSocket_SetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastHops {#fuchsia.posix.socket/StreamSocket.SetIpv6MulticastHops}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastHops_Result'>BaseSocket_SetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastInterface {#fuchsia.posix.socket/StreamSocket.SetIpv6MulticastInterface}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastInterface_Result'>BaseSocket_SetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastLoopback {#fuchsia.posix.socket/StreamSocket.SetIpv6MulticastLoopback}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastLoopback_Result'>BaseSocket_SetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpv6Only {#fuchsia.posix.socket/StreamSocket.SetIpv6Only}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpv6Only_Result'>BaseSocket_SetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### SetIpv6ReceiveTrafficClass {#fuchsia.posix.socket/StreamSocket.SetIpv6ReceiveTrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetIpv6ReceiveTrafficClass_Result'>BaseSocket_SetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetIpv6TrafficClass {#fuchsia.posix.socket/StreamSocket.SetIpv6TrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code></p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6TrafficClass_Result'>BaseSocket_SetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetKeepAlive {#fuchsia.posix.socket/StreamSocket.SetKeepAlive}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetKeepAlive_Result'>BaseSocket_SetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### SetLinger {#fuchsia.posix.socket/StreamSocket.SetLinger}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetLinger_Result'>BaseSocket_SetLinger_Result</a></code>
            </td>
        </tr></table>

### SetNoCheck {#fuchsia.posix.socket/StreamSocket.SetNoCheck}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetNoCheck_Result'>BaseSocket_SetNoCheck_Result</a></code>
            </td>
        </tr></table>

### SetOutOfBandInline {#fuchsia.posix.socket/StreamSocket.SetOutOfBandInline}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetOutOfBandInline_Result'>BaseSocket_SetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### SetReceiveBuffer {#fuchsia.posix.socket/StreamSocket.SetReceiveBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReceiveBuffer_Result'>BaseSocket_SetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### SetReuseAddress {#fuchsia.posix.socket/StreamSocket.SetReuseAddress}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetReuseAddress_Result'>BaseSocket_SetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### SetReusePort {#fuchsia.posix.socket/StreamSocket.SetReusePort}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetReusePort_Result'>BaseSocket_SetReusePort_Result</a></code>
            </td>
        </tr></table>

### SetSendBuffer {#fuchsia.posix.socket/StreamSocket.SetSendBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSendBuffer_Result'>BaseSocket_SetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### SetSockOpt {#fuchsia.posix.socket/StreamSocket.SetSockOpt}

<p>Sets the value of a socket option.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>level</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr><tr>
            <td><code>optname</code></td>
            <td>
                <code>int16</code>
            </td>
        </tr><tr>
            <td><code>optval</code></td>
            <td>
                <code><a class='link' href='#sockopt'>sockopt</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSockOpt_Result'>BaseSocket_SetSockOpt_Result</a></code>
            </td>
        </tr></table>

### SetTcpCongestion {#fuchsia.posix.socket/StreamSocket.SetTcpCongestion}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_CONGESTION</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#TcpCongestionControl'>TcpCongestionControl</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpCongestion_Result'>StreamSocket_SetTcpCongestion_Result</a></code>
            </td>
        </tr></table>

### SetTcpCork {#fuchsia.posix.socket/StreamSocket.SetTcpCork}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_CORK</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#StreamSocket_SetTcpCork_Result'>StreamSocket_SetTcpCork_Result</a></code>
            </td>
        </tr></table>

### SetTcpDeferAccept {#fuchsia.posix.socket/StreamSocket.SetTcpDeferAccept}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_DEFER_ACCEPT</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpDeferAccept_Result'>StreamSocket_SetTcpDeferAccept_Result</a></code>
            </td>
        </tr></table>

### SetTcpKeepAliveCount {#fuchsia.posix.socket/StreamSocket.SetTcpKeepAliveCount}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_KEEPCNT</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveCount_Result'>StreamSocket_SetTcpKeepAliveCount_Result</a></code>
            </td>
        </tr></table>

### SetTcpKeepAliveIdle {#fuchsia.posix.socket/StreamSocket.SetTcpKeepAliveIdle}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_KEEPIDLE</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveIdle_Result'>StreamSocket_SetTcpKeepAliveIdle_Result</a></code>
            </td>
        </tr></table>

### SetTcpKeepAliveInterval {#fuchsia.posix.socket/StreamSocket.SetTcpKeepAliveInterval}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_KEEPINTVL</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveInterval_Result'>StreamSocket_SetTcpKeepAliveInterval_Result</a></code>
            </td>
        </tr></table>

### SetTcpLinger {#fuchsia.posix.socket/StreamSocket.SetTcpLinger}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_LINGER2</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_secs</code></td>
            <td>
                <code><a class='link' href='#OptionalUint32'>OptionalUint32</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpLinger_Result'>StreamSocket_SetTcpLinger_Result</a></code>
            </td>
        </tr></table>

### SetTcpMaxSegment {#fuchsia.posix.socket/StreamSocket.SetTcpMaxSegment}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_MAXSEG</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpMaxSegment_Result'>StreamSocket_SetTcpMaxSegment_Result</a></code>
            </td>
        </tr></table>

### SetTcpNoDelay {#fuchsia.posix.socket/StreamSocket.SetTcpNoDelay}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_NODELAY</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#StreamSocket_SetTcpNoDelay_Result'>StreamSocket_SetTcpNoDelay_Result</a></code>
            </td>
        </tr></table>

### SetTcpQuickAck {#fuchsia.posix.socket/StreamSocket.SetTcpQuickAck}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_QUICKACK</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#StreamSocket_SetTcpQuickAck_Result'>StreamSocket_SetTcpQuickAck_Result</a></code>
            </td>
        </tr></table>

### SetTcpSynCount {#fuchsia.posix.socket/StreamSocket.SetTcpSynCount}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_SYNCNT</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpSynCount_Result'>StreamSocket_SetTcpSynCount_Result</a></code>
            </td>
        </tr></table>

### SetTcpUserTimeout {#fuchsia.posix.socket/StreamSocket.SetTcpUserTimeout}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_USER_TIMEOUT</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_millis</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpUserTimeout_Result'>StreamSocket_SetTcpUserTimeout_Result</a></code>
            </td>
        </tr></table>

### SetTcpWindowClamp {#fuchsia.posix.socket/StreamSocket.SetTcpWindowClamp}

<p>Set <code>SOL_TCP</code> -&gt; <code>TCP_WINDOW_CLAMP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpWindowClamp_Result'>StreamSocket_SetTcpWindowClamp_Result</a></code>
            </td>
        </tr></table>

### SetTimestamp {#fuchsia.posix.socket/StreamSocket.SetTimestamp}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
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
                <code><a class='link' href='#BaseSocket_SetTimestamp_Result'>BaseSocket_SetTimestamp_Result</a></code>
            </td>
        </tr></table>

### Sync {#fuchsia.posix.socket/StreamSocket.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BaseSocket_AddIpMembership_Response {#BaseSocket_AddIpMembership_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=167)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_AddIpv6Membership_Response {#BaseSocket_AddIpv6Membership_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=172)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_Bind_Response {#BaseSocket_Bind_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=39)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_Connect_Response {#BaseSocket_Connect_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_Disconnect_Response {#BaseSocket_Disconnect_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=43)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_DropIpMembership_Response {#BaseSocket_DropIpMembership_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=169)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_DropIpv6Membership_Response {#BaseSocket_DropIpv6Membership_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=174)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_GetAcceptConn_Response {#BaseSocket_GetAcceptConn_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=115)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetAcceptConn_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetBindToDevice_Response {#BaseSocket_GetBindToDevice_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=120)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetBindToDevice_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#interface_name'>interface_name</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetBroadcast_Response {#BaseSocket_GetBroadcast_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=72)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetBroadcast_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetError_Response {#BaseSocket_GetError_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=67)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_GetIpMulticastInterface_Response {#BaseSocket_GetIpMulticastInterface_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=152)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpMulticastInterface_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpMulticastLoopback_Response {#BaseSocket_GetIpMulticastLoopback_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=164)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpMulticastLoopback_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpMulticastTtl_Response {#BaseSocket_GetIpMulticastTtl_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=159)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpMulticastTtl_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpPacketInfo_Response {#BaseSocket_GetIpPacketInfo_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=142)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpPacketInfo_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpReceiveTypeOfService_Response {#BaseSocket_GetIpReceiveTypeOfService_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=147)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpReceiveTypeOfService_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpTtl_Response {#BaseSocket_GetIpTtl_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=137)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpTtl_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpTypeOfService_Response {#BaseSocket_GetIpTypeOfService_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=130)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpTypeOfService_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpv6MulticastHops_Response {#BaseSocket_GetIpv6MulticastHops_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=186)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpv6MulticastHops_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpv6MulticastInterface_Response {#BaseSocket_GetIpv6MulticastInterface_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=179)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpv6MulticastInterface_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpv6MulticastLoopback_Response {#BaseSocket_GetIpv6MulticastLoopback_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=191)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpv6MulticastLoopback_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpv6Only_Response {#BaseSocket_GetIpv6Only_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=196)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpv6Only_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpv6ReceiveTrafficClass_Response {#BaseSocket_GetIpv6ReceiveTrafficClass_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=203)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpv6ReceiveTrafficClass_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetIpv6TrafficClass_Response {#BaseSocket_GetIpv6TrafficClass_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=212)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetIpv6TrafficClass_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetKeepAlive_Response {#BaseSocket_GetKeepAlive_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=87)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetKeepAlive_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetLinger_Response {#BaseSocket_GetLinger_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=102)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetLinger_Response.linger">
            <td><code>linger</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BaseSocket_GetLinger_Response.length_secs">
            <td><code>length_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetNoCheck_Response {#BaseSocket_GetNoCheck_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=97)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetNoCheck_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetOutOfBandInline_Response {#BaseSocket_GetOutOfBandInline_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=92)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetOutOfBandInline_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetPeerName_Response {#BaseSocket_GetPeerName_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=47)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetPeerName_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetReceiveBuffer_Response {#BaseSocket_GetReceiveBuffer_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=82)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetReceiveBuffer_Response.value_bytes">
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetReuseAddress_Response {#BaseSocket_GetReuseAddress_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=61)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetReuseAddress_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetReusePort_Response {#BaseSocket_GetReusePort_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=107)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetReusePort_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetSendBuffer_Response {#BaseSocket_GetSendBuffer_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=77)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetSendBuffer_Response.value_bytes">
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetSockName_Response {#BaseSocket_GetSockName_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetSockName_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetSockOpt_Response {#BaseSocket_GetSockOpt_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=56)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetSockOpt_Response.optval">
            <td><code>optval</code></td>
            <td>
                <code><a class='link' href='#sockopt'>sockopt</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetTimestamp_Response {#BaseSocket_GetTimestamp_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=125)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetTimestamp_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_SetBindToDevice_Response {#BaseSocket_SetBindToDevice_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=118)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetBroadcast_Response {#BaseSocket_SetBroadcast_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=70)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpMulticastInterface_Response {#BaseSocket_SetIpMulticastInterface_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=150)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpMulticastLoopback_Response {#BaseSocket_SetIpMulticastLoopback_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=162)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpMulticastTtl_Response {#BaseSocket_SetIpMulticastTtl_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=157)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpPacketInfo_Response {#BaseSocket_SetIpPacketInfo_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=140)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpReceiveTypeOfService_Response {#BaseSocket_SetIpReceiveTypeOfService_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=145)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpTtl_Response {#BaseSocket_SetIpTtl_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=135)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpTypeOfService_Response {#BaseSocket_SetIpTypeOfService_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=128)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpv6MulticastHops_Response {#BaseSocket_SetIpv6MulticastHops_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=184)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpv6MulticastInterface_Response {#BaseSocket_SetIpv6MulticastInterface_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=177)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpv6MulticastLoopback_Response {#BaseSocket_SetIpv6MulticastLoopback_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=189)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpv6Only_Response {#BaseSocket_SetIpv6Only_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=194)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpv6ReceiveTrafficClass_Response {#BaseSocket_SetIpv6ReceiveTrafficClass_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=201)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetIpv6TrafficClass_Response {#BaseSocket_SetIpv6TrafficClass_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=210)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetKeepAlive_Response {#BaseSocket_SetKeepAlive_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=85)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetLinger_Response {#BaseSocket_SetLinger_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=100)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetNoCheck_Response {#BaseSocket_SetNoCheck_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=95)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetOutOfBandInline_Response {#BaseSocket_SetOutOfBandInline_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=90)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetReceiveBuffer_Response {#BaseSocket_SetReceiveBuffer_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=80)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetReuseAddress_Response {#BaseSocket_SetReuseAddress_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=59)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetReusePort_Response {#BaseSocket_SetReusePort_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=105)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetSendBuffer_Response {#BaseSocket_SetSendBuffer_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=75)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetSockOpt_Response {#BaseSocket_SetSockOpt_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=52)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BaseSocket_SetTimestamp_Response {#BaseSocket_SetTimestamp_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=123)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DatagramSocket_GetInfo_Response {#DatagramSocket_GetInfo_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=298)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocket_GetInfo_Response.domain">
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='#Domain'>Domain</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocket_GetInfo_Response.proto">
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketProtocol'>DatagramSocketProtocol</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocket_RecvMsg_Response {#DatagramSocket_RecvMsg_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=293)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocket_RecvMsg_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocket_RecvMsg_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocket_RecvMsg_Response.control">
            <td><code>control</code></td>
            <td>
                <code><a class='link' href='#RecvControlData'>RecvControlData</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocket_RecvMsg_Response.truncated">
            <td><code>truncated</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocket_SendMsg_Response {#DatagramSocket_SendMsg_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=295)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocket_SendMsg_Response.len">
            <td><code>len</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocket_Shutdown_Response {#DatagramSocket_Shutdown_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=290)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Empty {#Empty}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=247)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### IpMulticastMembership {#IpMulticastMembership}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=216)*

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

### Ipv6MulticastMembership {#Ipv6MulticastMembership}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=226)*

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

### Provider_DatagramSocket_Response {#Provider_DatagramSocket_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=560)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_DatagramSocket_Response.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket'>DatagramSocket</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Provider_InterfaceIndexToName_Response {#Provider_InterfaceIndexToName_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=564)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_InterfaceIndexToName_Response.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#interface_name'>interface_name</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Provider_InterfaceNameToFlags_Response {#Provider_InterfaceNameToFlags_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=570)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_InterfaceNameToFlags_Response.flags">
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#InterfaceFlags'>InterfaceFlags</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Provider_InterfaceNameToIndex_Response {#Provider_InterfaceNameToIndex_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=567)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_InterfaceNameToIndex_Response.index">
            <td><code>index</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Provider_StreamSocket_Response {#Provider_StreamSocket_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=558)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_StreamSocket_Response.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#StreamSocket'>StreamSocket</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_Accept_Response {#StreamSocket_Accept_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=316)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_Accept_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StreamSocket_Accept_Response.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#StreamSocket'>StreamSocket</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetInfo_Response {#StreamSocket_GetInfo_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=319)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetInfo_Response.domain">
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='#Domain'>Domain</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StreamSocket_GetInfo_Response.proto">
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#StreamSocketProtocol'>StreamSocketProtocol</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpCongestion_Response {#StreamSocket_GetTcpCongestion_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=382)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpCongestion_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#TcpCongestionControl'>TcpCongestionControl</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpCork_Response {#StreamSocket_GetTcpCork_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=334)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpCork_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpDeferAccept_Response {#StreamSocket_GetTcpDeferAccept_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=364)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpDeferAccept_Response.value_secs">
            <td><code>value_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpInfo_Response {#StreamSocket_GetTcpInfo_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=372)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#TcpInfo'>TcpInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpKeepAliveCount_Response {#StreamSocket_GetTcpKeepAliveCount_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=349)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpKeepAliveCount_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpKeepAliveIdle_Response {#StreamSocket_GetTcpKeepAliveIdle_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=339)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpKeepAliveIdle_Response.value_secs">
            <td><code>value_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpKeepAliveInterval_Response {#StreamSocket_GetTcpKeepAliveInterval_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=344)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpKeepAliveInterval_Response.value_secs">
            <td><code>value_secs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpLinger_Response {#StreamSocket_GetTcpLinger_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=359)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpLinger_Response.value_secs">
            <td><code>value_secs</code></td>
            <td>
                <code><a class='link' href='#OptionalUint32'>OptionalUint32</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpMaxSegment_Response {#StreamSocket_GetTcpMaxSegment_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=329)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpMaxSegment_Response.value_bytes">
            <td><code>value_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpNoDelay_Response {#StreamSocket_GetTcpNoDelay_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=324)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpNoDelay_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpQuickAck_Response {#StreamSocket_GetTcpQuickAck_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=377)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpQuickAck_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpSynCount_Response {#StreamSocket_GetTcpSynCount_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=354)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpSynCount_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpUserTimeout_Response {#StreamSocket_GetTcpUserTimeout_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=387)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpUserTimeout_Response.value_millis">
            <td><code>value_millis</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_GetTcpWindowClamp_Response {#StreamSocket_GetTcpWindowClamp_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=369)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpWindowClamp_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StreamSocket_Listen_Response {#StreamSocket_Listen_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=314)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpCongestion_Response {#StreamSocket_SetTcpCongestion_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=380)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpCork_Response {#StreamSocket_SetTcpCork_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=332)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpDeferAccept_Response {#StreamSocket_SetTcpDeferAccept_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=362)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpKeepAliveCount_Response {#StreamSocket_SetTcpKeepAliveCount_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=347)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpKeepAliveIdle_Response {#StreamSocket_SetTcpKeepAliveIdle_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=337)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpKeepAliveInterval_Response {#StreamSocket_SetTcpKeepAliveInterval_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=342)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpLinger_Response {#StreamSocket_SetTcpLinger_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=357)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpMaxSegment_Response {#StreamSocket_SetTcpMaxSegment_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=327)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpNoDelay_Response {#StreamSocket_SetTcpNoDelay_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=322)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpQuickAck_Response {#StreamSocket_SetTcpQuickAck_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=375)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpSynCount_Response {#StreamSocket_SetTcpSynCount_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=352)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpUserTimeout_Response {#StreamSocket_SetTcpUserTimeout_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=385)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### StreamSocket_SetTcpWindowClamp_Response {#StreamSocket_SetTcpWindowClamp_Response}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=367)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### DatagramSocketProtocol {#DatagramSocketProtocol}
Type: <code>uint32</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=505)*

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

### Domain {#Domain}
Type: <code>int16</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=491)*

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

### StreamSocketProtocol {#StreamSocketProtocol}
Type: <code>uint32</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=524)*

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

### TcpCongestionControl {#TcpCongestionControl}
Type: <code>uint32</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=395)*

<p>TCP congestion control modes.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TcpCongestionControl.RENO">
            <td><code>RENO</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="TcpCongestionControl.CUBIC">
            <td><code>CUBIC</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### TcpCongestionControlState {#TcpCongestionControlState}
Type: <code>uint32</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=401)*

<p>TCP congestion control state machine state.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TcpCongestionControlState.OPEN">
            <td><code>OPEN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="TcpCongestionControlState.DISORDER">
            <td><code>DISORDER</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="TcpCongestionControlState.CONGESTION_WINDOW_REDUCED">
            <td><code>CONGESTION_WINDOW_REDUCED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="TcpCongestionControlState.RECOVERY">
            <td><code>RECOVERY</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="TcpCongestionControlState.LOSS">
            <td><code>LOSS</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### InterfaceAddresses {#InterfaceAddresses}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=470)*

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
                <code><a class='link' href='#interface_name'>interface_name</a></code>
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

### RecvControlData {#RecvControlData}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=255)*

<p>Ancillary data for received datagram sockets.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### SendControlData {#SendControlData}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=251)*

<p>Ancillary data for sending datagram sockets.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### TcpInfo {#TcpInfo}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=410)*

<p>TCP protocol state.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TcpInfo.">
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.ca_state">
            <td>2</td>
            <td><code>ca_state</code></td>
            <td>
                <code><a class='link' href='#TcpCongestionControlState'>TcpCongestionControlState</a></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>4</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>5</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>6</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>7</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>8</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>9</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>10</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.rto_usec">
            <td>11</td>
            <td><code>rto_usec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>12</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>13</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>14</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>15</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>16</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>17</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>18</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>19</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>20</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>21</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>22</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>23</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>24</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>25</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.rtt_usec">
            <td>26</td>
            <td><code>rtt_usec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.rtt_var_usec">
            <td>27</td>
            <td><code>rtt_var_usec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.snd_ssthresh">
            <td>28</td>
            <td><code>snd_ssthresh</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.snd_cwnd">
            <td>29</td>
            <td><code>snd_cwnd</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>30</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>31</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>32</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>33</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>34</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>35</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>36</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>37</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>38</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>39</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>40</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>41</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>42</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>43</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>44</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>45</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>46</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>47</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>48</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>49</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>50</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>51</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>52</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>53</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.reorder_seen">
            <td>54</td>
            <td><code>reorder_seen</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>55</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="TcpInfo.">
            <td>56</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### BaseSocket_AddIpMembership_Result {#BaseSocket_AddIpMembership_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=167)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_AddIpMembership_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpMembership_Response'>BaseSocket_AddIpMembership_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_AddIpMembership_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_AddIpv6Membership_Result {#BaseSocket_AddIpv6Membership_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=172)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_AddIpv6Membership_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_AddIpv6Membership_Response'>BaseSocket_AddIpv6Membership_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_AddIpv6Membership_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_Bind_Result {#BaseSocket_Bind_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=39)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_Bind_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Bind_Response'>BaseSocket_Bind_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_Bind_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_Connect_Result {#BaseSocket_Connect_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=41)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_Connect_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Connect_Response'>BaseSocket_Connect_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_Connect_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_Disconnect_Result {#BaseSocket_Disconnect_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=43)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_Disconnect_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_Disconnect_Response'>BaseSocket_Disconnect_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_Disconnect_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_DropIpMembership_Result {#BaseSocket_DropIpMembership_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=169)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_DropIpMembership_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpMembership_Response'>BaseSocket_DropIpMembership_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_DropIpMembership_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_DropIpv6Membership_Result {#BaseSocket_DropIpv6Membership_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=174)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_DropIpv6Membership_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_DropIpv6Membership_Response'>BaseSocket_DropIpv6Membership_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_DropIpv6Membership_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetAcceptConn_Result {#BaseSocket_GetAcceptConn_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=115)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetAcceptConn_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetAcceptConn_Response'>BaseSocket_GetAcceptConn_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetAcceptConn_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetBindToDevice_Result {#BaseSocket_GetBindToDevice_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=120)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetBindToDevice_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBindToDevice_Response'>BaseSocket_GetBindToDevice_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetBindToDevice_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetBroadcast_Result {#BaseSocket_GetBroadcast_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=72)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetBroadcast_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBroadcast_Response'>BaseSocket_GetBroadcast_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetBroadcast_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetError_Result {#BaseSocket_GetError_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=67)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetError_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetError_Response'>BaseSocket_GetError_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetError_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpMulticastInterface_Result {#BaseSocket_GetIpMulticastInterface_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=152)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpMulticastInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastInterface_Response'>BaseSocket_GetIpMulticastInterface_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpMulticastInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpMulticastLoopback_Result {#BaseSocket_GetIpMulticastLoopback_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=164)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpMulticastLoopback_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastLoopback_Response'>BaseSocket_GetIpMulticastLoopback_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpMulticastLoopback_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpMulticastTtl_Result {#BaseSocket_GetIpMulticastTtl_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=159)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpMulticastTtl_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpMulticastTtl_Response'>BaseSocket_GetIpMulticastTtl_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpMulticastTtl_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpPacketInfo_Result {#BaseSocket_GetIpPacketInfo_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=142)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpPacketInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpPacketInfo_Response'>BaseSocket_GetIpPacketInfo_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpPacketInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpReceiveTypeOfService_Result {#BaseSocket_GetIpReceiveTypeOfService_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=147)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpReceiveTypeOfService_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpReceiveTypeOfService_Response'>BaseSocket_GetIpReceiveTypeOfService_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpReceiveTypeOfService_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpTtl_Result {#BaseSocket_GetIpTtl_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=137)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpTtl_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpTtl_Response'>BaseSocket_GetIpTtl_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpTtl_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpTypeOfService_Result {#BaseSocket_GetIpTypeOfService_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=130)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpTypeOfService_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpTypeOfService_Response'>BaseSocket_GetIpTypeOfService_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpTypeOfService_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpv6MulticastHops_Result {#BaseSocket_GetIpv6MulticastHops_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=186)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpv6MulticastHops_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastHops_Response'>BaseSocket_GetIpv6MulticastHops_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpv6MulticastHops_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpv6MulticastInterface_Result {#BaseSocket_GetIpv6MulticastInterface_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=179)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpv6MulticastInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastInterface_Response'>BaseSocket_GetIpv6MulticastInterface_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpv6MulticastInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpv6MulticastLoopback_Result {#BaseSocket_GetIpv6MulticastLoopback_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=191)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpv6MulticastLoopback_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6MulticastLoopback_Response'>BaseSocket_GetIpv6MulticastLoopback_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpv6MulticastLoopback_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpv6Only_Result {#BaseSocket_GetIpv6Only_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=196)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpv6Only_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6Only_Response'>BaseSocket_GetIpv6Only_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpv6Only_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpv6ReceiveTrafficClass_Result {#BaseSocket_GetIpv6ReceiveTrafficClass_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=203)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpv6ReceiveTrafficClass_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6ReceiveTrafficClass_Response'>BaseSocket_GetIpv6ReceiveTrafficClass_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpv6ReceiveTrafficClass_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetIpv6TrafficClass_Result {#BaseSocket_GetIpv6TrafficClass_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=212)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetIpv6TrafficClass_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetIpv6TrafficClass_Response'>BaseSocket_GetIpv6TrafficClass_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetIpv6TrafficClass_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetKeepAlive_Result {#BaseSocket_GetKeepAlive_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=87)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetKeepAlive_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetKeepAlive_Response'>BaseSocket_GetKeepAlive_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetKeepAlive_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetLinger_Result {#BaseSocket_GetLinger_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=102)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetLinger_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetLinger_Response'>BaseSocket_GetLinger_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetLinger_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetNoCheck_Result {#BaseSocket_GetNoCheck_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=97)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetNoCheck_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetNoCheck_Response'>BaseSocket_GetNoCheck_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetNoCheck_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetOutOfBandInline_Result {#BaseSocket_GetOutOfBandInline_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=92)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetOutOfBandInline_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetOutOfBandInline_Response'>BaseSocket_GetOutOfBandInline_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetOutOfBandInline_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetPeerName_Result {#BaseSocket_GetPeerName_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=47)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetPeerName_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetPeerName_Response'>BaseSocket_GetPeerName_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetPeerName_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetReceiveBuffer_Result {#BaseSocket_GetReceiveBuffer_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=82)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetReceiveBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReceiveBuffer_Response'>BaseSocket_GetReceiveBuffer_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetReceiveBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetReuseAddress_Result {#BaseSocket_GetReuseAddress_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=61)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetReuseAddress_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReuseAddress_Response'>BaseSocket_GetReuseAddress_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetReuseAddress_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetReusePort_Result {#BaseSocket_GetReusePort_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=107)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetReusePort_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReusePort_Response'>BaseSocket_GetReusePort_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetReusePort_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetSendBuffer_Result {#BaseSocket_GetSendBuffer_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=77)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetSendBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSendBuffer_Response'>BaseSocket_GetSendBuffer_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetSendBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetSockName_Result {#BaseSocket_GetSockName_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=45)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetSockName_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSockName_Response'>BaseSocket_GetSockName_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetSockName_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetSockOpt_Result {#BaseSocket_GetSockOpt_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=56)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetSockOpt_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSockOpt_Response'>BaseSocket_GetSockOpt_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetSockOpt_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_GetTimestamp_Result {#BaseSocket_GetTimestamp_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=125)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetTimestamp_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetTimestamp_Response'>BaseSocket_GetTimestamp_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_GetTimestamp_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetBindToDevice_Result {#BaseSocket_SetBindToDevice_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=118)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetBindToDevice_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBindToDevice_Response'>BaseSocket_SetBindToDevice_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetBindToDevice_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetBroadcast_Result {#BaseSocket_SetBroadcast_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=70)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetBroadcast_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBroadcast_Response'>BaseSocket_SetBroadcast_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetBroadcast_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpMulticastInterface_Result {#BaseSocket_SetIpMulticastInterface_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=150)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpMulticastInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastInterface_Response'>BaseSocket_SetIpMulticastInterface_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpMulticastInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpMulticastLoopback_Result {#BaseSocket_SetIpMulticastLoopback_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=162)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpMulticastLoopback_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastLoopback_Response'>BaseSocket_SetIpMulticastLoopback_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpMulticastLoopback_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpMulticastTtl_Result {#BaseSocket_SetIpMulticastTtl_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=157)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpMulticastTtl_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpMulticastTtl_Response'>BaseSocket_SetIpMulticastTtl_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpMulticastTtl_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpPacketInfo_Result {#BaseSocket_SetIpPacketInfo_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=140)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpPacketInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpPacketInfo_Response'>BaseSocket_SetIpPacketInfo_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpPacketInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpReceiveTypeOfService_Result {#BaseSocket_SetIpReceiveTypeOfService_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=145)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpReceiveTypeOfService_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpReceiveTypeOfService_Response'>BaseSocket_SetIpReceiveTypeOfService_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpReceiveTypeOfService_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpTtl_Result {#BaseSocket_SetIpTtl_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=135)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpTtl_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTtl_Response'>BaseSocket_SetIpTtl_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpTtl_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpTypeOfService_Result {#BaseSocket_SetIpTypeOfService_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=128)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpTypeOfService_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpTypeOfService_Response'>BaseSocket_SetIpTypeOfService_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpTypeOfService_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpv6MulticastHops_Result {#BaseSocket_SetIpv6MulticastHops_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=184)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpv6MulticastHops_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastHops_Response'>BaseSocket_SetIpv6MulticastHops_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpv6MulticastHops_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpv6MulticastInterface_Result {#BaseSocket_SetIpv6MulticastInterface_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=177)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpv6MulticastInterface_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastInterface_Response'>BaseSocket_SetIpv6MulticastInterface_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpv6MulticastInterface_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpv6MulticastLoopback_Result {#BaseSocket_SetIpv6MulticastLoopback_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=189)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpv6MulticastLoopback_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6MulticastLoopback_Response'>BaseSocket_SetIpv6MulticastLoopback_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpv6MulticastLoopback_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpv6Only_Result {#BaseSocket_SetIpv6Only_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=194)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpv6Only_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6Only_Response'>BaseSocket_SetIpv6Only_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpv6Only_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpv6ReceiveTrafficClass_Result {#BaseSocket_SetIpv6ReceiveTrafficClass_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=201)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpv6ReceiveTrafficClass_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6ReceiveTrafficClass_Response'>BaseSocket_SetIpv6ReceiveTrafficClass_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpv6ReceiveTrafficClass_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetIpv6TrafficClass_Result {#BaseSocket_SetIpv6TrafficClass_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=210)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetIpv6TrafficClass_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetIpv6TrafficClass_Response'>BaseSocket_SetIpv6TrafficClass_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetIpv6TrafficClass_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetKeepAlive_Result {#BaseSocket_SetKeepAlive_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=85)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetKeepAlive_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetKeepAlive_Response'>BaseSocket_SetKeepAlive_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetKeepAlive_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetLinger_Result {#BaseSocket_SetLinger_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=100)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetLinger_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetLinger_Response'>BaseSocket_SetLinger_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetLinger_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetNoCheck_Result {#BaseSocket_SetNoCheck_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=95)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetNoCheck_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetNoCheck_Response'>BaseSocket_SetNoCheck_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetNoCheck_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetOutOfBandInline_Result {#BaseSocket_SetOutOfBandInline_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=90)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetOutOfBandInline_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetOutOfBandInline_Response'>BaseSocket_SetOutOfBandInline_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetOutOfBandInline_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetReceiveBuffer_Result {#BaseSocket_SetReceiveBuffer_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=80)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetReceiveBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReceiveBuffer_Response'>BaseSocket_SetReceiveBuffer_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetReceiveBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetReuseAddress_Result {#BaseSocket_SetReuseAddress_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=59)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetReuseAddress_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReuseAddress_Response'>BaseSocket_SetReuseAddress_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetReuseAddress_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetReusePort_Result {#BaseSocket_SetReusePort_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=105)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetReusePort_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReusePort_Response'>BaseSocket_SetReusePort_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetReusePort_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetSendBuffer_Result {#BaseSocket_SetSendBuffer_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=75)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetSendBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSendBuffer_Response'>BaseSocket_SetSendBuffer_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetSendBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetSockOpt_Result {#BaseSocket_SetSockOpt_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=52)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetSockOpt_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSockOpt_Response'>BaseSocket_SetSockOpt_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetSockOpt_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### BaseSocket_SetTimestamp_Result {#BaseSocket_SetTimestamp_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=123)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetTimestamp_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetTimestamp_Response'>BaseSocket_SetTimestamp_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="BaseSocket_SetTimestamp_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### DatagramSocket_GetInfo_Result {#DatagramSocket_GetInfo_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=298)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocket_GetInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_GetInfo_Response'>DatagramSocket_GetInfo_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DatagramSocket_GetInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### DatagramSocket_RecvMsg_Result {#DatagramSocket_RecvMsg_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=293)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocket_RecvMsg_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_RecvMsg_Response'>DatagramSocket_RecvMsg_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DatagramSocket_RecvMsg_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### DatagramSocket_SendMsg_Result {#DatagramSocket_SendMsg_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=295)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocket_SendMsg_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_SendMsg_Response'>DatagramSocket_SendMsg_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DatagramSocket_SendMsg_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### DatagramSocket_Shutdown_Result {#DatagramSocket_Shutdown_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=290)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocket_Shutdown_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_Shutdown_Response'>DatagramSocket_Shutdown_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DatagramSocket_Shutdown_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### OptionalUint32 {#OptionalUint32}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=242)*

<p>An optional uint32 value.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="OptionalUint32.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="OptionalUint32.unset">
            <td><code>unset</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td></td>
        </tr></table>

### OptionalUint8 {#OptionalUint8}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=235)*

<p>An optional byte value.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="OptionalUint8.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="OptionalUint8.unset">
            <td><code>unset</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td></td>
        </tr></table>

### Provider_DatagramSocket_Result {#Provider_DatagramSocket_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=560)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Provider_DatagramSocket_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_DatagramSocket_Response'>Provider_DatagramSocket_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Provider_DatagramSocket_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### Provider_InterfaceIndexToName_Result {#Provider_InterfaceIndexToName_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=564)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Provider_InterfaceIndexToName_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceIndexToName_Response'>Provider_InterfaceIndexToName_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Provider_InterfaceIndexToName_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Provider_InterfaceNameToFlags_Result {#Provider_InterfaceNameToFlags_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=570)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Provider_InterfaceNameToFlags_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceNameToFlags_Response'>Provider_InterfaceNameToFlags_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Provider_InterfaceNameToFlags_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Provider_InterfaceNameToIndex_Result {#Provider_InterfaceNameToIndex_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=567)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Provider_InterfaceNameToIndex_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceNameToIndex_Response'>Provider_InterfaceNameToIndex_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Provider_InterfaceNameToIndex_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Provider_StreamSocket_Result {#Provider_StreamSocket_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=558)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Provider_StreamSocket_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_StreamSocket_Response'>Provider_StreamSocket_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Provider_StreamSocket_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_Accept_Result {#StreamSocket_Accept_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=316)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_Accept_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_Accept_Response'>StreamSocket_Accept_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_Accept_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetInfo_Result {#StreamSocket_GetInfo_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=319)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetInfo_Response'>StreamSocket_GetInfo_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpCongestion_Result {#StreamSocket_GetTcpCongestion_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=382)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpCongestion_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpCongestion_Response'>StreamSocket_GetTcpCongestion_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpCongestion_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpCork_Result {#StreamSocket_GetTcpCork_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=334)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpCork_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpCork_Response'>StreamSocket_GetTcpCork_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpCork_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpDeferAccept_Result {#StreamSocket_GetTcpDeferAccept_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=364)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpDeferAccept_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpDeferAccept_Response'>StreamSocket_GetTcpDeferAccept_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpDeferAccept_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpInfo_Result {#StreamSocket_GetTcpInfo_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=372)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpInfo_Response'>StreamSocket_GetTcpInfo_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpKeepAliveCount_Result {#StreamSocket_GetTcpKeepAliveCount_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=349)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpKeepAliveCount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveCount_Response'>StreamSocket_GetTcpKeepAliveCount_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpKeepAliveCount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpKeepAliveIdle_Result {#StreamSocket_GetTcpKeepAliveIdle_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=339)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpKeepAliveIdle_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveIdle_Response'>StreamSocket_GetTcpKeepAliveIdle_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpKeepAliveIdle_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpKeepAliveInterval_Result {#StreamSocket_GetTcpKeepAliveInterval_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=344)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpKeepAliveInterval_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveInterval_Response'>StreamSocket_GetTcpKeepAliveInterval_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpKeepAliveInterval_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpLinger_Result {#StreamSocket_GetTcpLinger_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=359)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpLinger_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpLinger_Response'>StreamSocket_GetTcpLinger_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpLinger_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpMaxSegment_Result {#StreamSocket_GetTcpMaxSegment_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=329)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpMaxSegment_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpMaxSegment_Response'>StreamSocket_GetTcpMaxSegment_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpMaxSegment_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpNoDelay_Result {#StreamSocket_GetTcpNoDelay_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=324)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpNoDelay_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpNoDelay_Response'>StreamSocket_GetTcpNoDelay_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpNoDelay_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpQuickAck_Result {#StreamSocket_GetTcpQuickAck_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=377)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpQuickAck_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpQuickAck_Response'>StreamSocket_GetTcpQuickAck_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpQuickAck_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpSynCount_Result {#StreamSocket_GetTcpSynCount_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=354)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpSynCount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpSynCount_Response'>StreamSocket_GetTcpSynCount_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpSynCount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpUserTimeout_Result {#StreamSocket_GetTcpUserTimeout_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=387)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpUserTimeout_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpUserTimeout_Response'>StreamSocket_GetTcpUserTimeout_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpUserTimeout_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_GetTcpWindowClamp_Result {#StreamSocket_GetTcpWindowClamp_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=369)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpWindowClamp_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpWindowClamp_Response'>StreamSocket_GetTcpWindowClamp_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_GetTcpWindowClamp_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_Listen_Result {#StreamSocket_Listen_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=314)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_Listen_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_Listen_Response'>StreamSocket_Listen_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_Listen_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpCongestion_Result {#StreamSocket_SetTcpCongestion_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=380)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpCongestion_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpCongestion_Response'>StreamSocket_SetTcpCongestion_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpCongestion_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpCork_Result {#StreamSocket_SetTcpCork_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=332)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpCork_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpCork_Response'>StreamSocket_SetTcpCork_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpCork_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpDeferAccept_Result {#StreamSocket_SetTcpDeferAccept_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=362)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpDeferAccept_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpDeferAccept_Response'>StreamSocket_SetTcpDeferAccept_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpDeferAccept_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpKeepAliveCount_Result {#StreamSocket_SetTcpKeepAliveCount_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=347)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpKeepAliveCount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveCount_Response'>StreamSocket_SetTcpKeepAliveCount_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpKeepAliveCount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpKeepAliveIdle_Result {#StreamSocket_SetTcpKeepAliveIdle_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=337)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpKeepAliveIdle_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveIdle_Response'>StreamSocket_SetTcpKeepAliveIdle_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpKeepAliveIdle_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpKeepAliveInterval_Result {#StreamSocket_SetTcpKeepAliveInterval_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=342)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpKeepAliveInterval_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveInterval_Response'>StreamSocket_SetTcpKeepAliveInterval_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpKeepAliveInterval_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpLinger_Result {#StreamSocket_SetTcpLinger_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=357)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpLinger_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpLinger_Response'>StreamSocket_SetTcpLinger_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpLinger_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpMaxSegment_Result {#StreamSocket_SetTcpMaxSegment_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=327)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpMaxSegment_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpMaxSegment_Response'>StreamSocket_SetTcpMaxSegment_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpMaxSegment_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpNoDelay_Result {#StreamSocket_SetTcpNoDelay_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=322)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpNoDelay_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpNoDelay_Response'>StreamSocket_SetTcpNoDelay_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpNoDelay_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpQuickAck_Result {#StreamSocket_SetTcpQuickAck_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=375)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpQuickAck_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpQuickAck_Response'>StreamSocket_SetTcpQuickAck_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpQuickAck_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpSynCount_Result {#StreamSocket_SetTcpSynCount_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=352)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpSynCount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpSynCount_Response'>StreamSocket_SetTcpSynCount_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpSynCount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpUserTimeout_Result {#StreamSocket_SetTcpUserTimeout_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=385)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpUserTimeout_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpUserTimeout_Response'>StreamSocket_SetTcpUserTimeout_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpUserTimeout_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>

### StreamSocket_SetTcpWindowClamp_Result {#StreamSocket_SetTcpWindowClamp_Result}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=367)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpWindowClamp_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpWindowClamp_Response'>StreamSocket_SetTcpWindowClamp_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="StreamSocket_SetTcpWindowClamp_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### InterfaceFlags {#InterfaceFlags}
Type: <code>uint16</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=535)*

<p>Bits representing the interface flags as returned by the SIOCGIFFLAGS ioctl
operation. These bitmasks are intended to track the C API definition. For
example, <code>InterfaceFlags.UP</code> corresponds to <code>IFF_UP</code>, etc.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InterfaceFlags.UP">
            <td>UP</td>
            <td>1</td>
            <td></td>
        </tr><tr id="InterfaceFlags.BROADCAST">
            <td>BROADCAST</td>
            <td>2</td>
            <td></td>
        </tr><tr id="InterfaceFlags.DEBUG">
            <td>DEBUG</td>
            <td>4</td>
            <td></td>
        </tr><tr id="InterfaceFlags.LOOPBACK">
            <td>LOOPBACK</td>
            <td>8</td>
            <td></td>
        </tr><tr id="InterfaceFlags.POINTTOPOINT">
            <td>POINTTOPOINT</td>
            <td>16</td>
            <td></td>
        </tr><tr id="InterfaceFlags.NOTRAILERS">
            <td>NOTRAILERS</td>
            <td>32</td>
            <td></td>
        </tr><tr id="InterfaceFlags.RUNNING">
            <td>RUNNING</td>
            <td>64</td>
            <td></td>
        </tr><tr id="InterfaceFlags.NOARP">
            <td>NOARP</td>
            <td>128</td>
            <td></td>
        </tr><tr id="InterfaceFlags.PROMISC">
            <td>PROMISC</td>
            <td>256</td>
            <td></td>
        </tr><tr id="InterfaceFlags.ALLMULTI">
            <td>ALLMULTI</td>
            <td>512</td>
            <td></td>
        </tr><tr id="InterfaceFlags.LEADER">
            <td>LEADER</td>
            <td>1024</td>
            <td></td>
        </tr><tr id="InterfaceFlags.FOLLOWER">
            <td>FOLLOWER</td>
            <td>2048</td>
            <td></td>
        </tr><tr id="InterfaceFlags.MULTICAST">
            <td>MULTICAST</td>
            <td>4096</td>
            <td></td>
        </tr><tr id="InterfaceFlags.PORTSEL">
            <td>PORTSEL</td>
            <td>8192</td>
            <td></td>
        </tr><tr id="InterfaceFlags.AUTOMEDIA">
            <td>AUTOMEDIA</td>
            <td>16384</td>
            <td></td>
        </tr><tr id="InterfaceFlags.DYNAMIC">
            <td>DYNAMIC</td>
            <td>32768</td>
            <td></td>
        </tr></table>

### RecvMsgFlags {#RecvMsgFlags}
Type: <code>uint16</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=259)*

<p>Flags controlling RecvMsg behavior.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RecvMsgFlags.PEEK">
            <td>PEEK</td>
            <td>2</td>
            <td><p>Returns data from the receive queue without removing from it.</p>
<p>Equivalent to <code>MSG_PEEK</code>.</p>
</td>
        </tr></table>

### SendMsgFlags {#SendMsgFlags}
Type: <code>uint16</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=267)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SendMsgFlags.RESERVED">
            <td>RESERVED</td>
            <td>32768</td>
            <td></td>
        </tr></table>

### ShutdownMode {#ShutdownMode}
Type: <code>uint16</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=273)*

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



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="INTERFACE_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=19">INTERFACE_NAME_LENGTH</a></td>
            <td>
                    <code>15</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The maximum length of an interface name.</p>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="interface_name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=22">interface_name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#INTERFACE_NAME_LENGTH'>INTERFACE_NAME_LENGTH</a></code>]</td>
            <td><p>An interface name as a sequence of bytes.</p>
</td>
        </tr><tr id="sockopt">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=15">sockopt</a></td>
            <td>
                <code>vector</code>[<code>900</code>]</td>
            <td><p>Chosen to be large enough to hold whatever we might want to cram in it. So long as we support
socket options, we don't have a good sense of what we might want to send as payload.</p>
</td>
        </tr></table>

