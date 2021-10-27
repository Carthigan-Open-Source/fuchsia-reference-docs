<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.posix.socket



## **PROTOCOLS**

## BaseNetworkSocket {#BaseNetworkSocket}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=146)*

<p>A network socket.</p>


### AddIpMembership {#BaseNetworkSocket.AddIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_ADD_MEMBERSHIP</code></p>


#### Request {#BaseNetworkSocket.AddIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.AddIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_AddIpMembership_Result'>BaseNetworkSocket_AddIpMembership_Result</a></code>
            </td>
        </tr></table>

### AddIpv6Membership {#BaseNetworkSocket.AddIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_ADD_MEMBERSHIP</code>.</p>


#### Request {#BaseNetworkSocket.AddIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.AddIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_AddIpv6Membership_Result'>BaseNetworkSocket_AddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketAddIpMembership {#BaseNetworkSocket.BaseSocketAddIpMembership}

<p><b>DEPRECATED </b>- Use AddIpMembership instead</p>

#### Request {#BaseNetworkSocket.BaseSocketAddIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketAddIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketAddIpMembership_Result'>BaseNetworkSocket_BaseSocketAddIpMembership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketAddIpv6Membership {#BaseNetworkSocket.BaseSocketAddIpv6Membership}

<p><b>DEPRECATED </b>- Use AddIpv6Membership instead</p>

#### Request {#BaseNetworkSocket.BaseSocketAddIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketAddIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketAddIpv6Membership_Result'>BaseNetworkSocket_BaseSocketAddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketBind {#BaseNetworkSocket.BaseSocketBind}

<p><b>DEPRECATED </b>- Use Bind instead</p>

#### Request {#BaseNetworkSocket.BaseSocketBind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketBind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketBind_Result'>BaseNetworkSocket_BaseSocketBind_Result</a></code>
            </td>
        </tr></table>

### BaseSocketConnect {#BaseNetworkSocket.BaseSocketConnect}

<p><b>DEPRECATED </b>- Use Connect instead</p>

#### Request {#BaseNetworkSocket.BaseSocketConnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketConnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketConnect_Result'>BaseNetworkSocket_BaseSocketConnect_Result</a></code>
            </td>
        </tr></table>

### BaseSocketDisconnect {#BaseNetworkSocket.BaseSocketDisconnect}

<p><b>DEPRECATED </b>- Use Disconnect instead</p>

#### Request {#BaseNetworkSocket.BaseSocketDisconnect_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketDisconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketDisconnect_Result'>BaseNetworkSocket_BaseSocketDisconnect_Result</a></code>
            </td>
        </tr></table>

### BaseSocketDropIpMembership {#BaseNetworkSocket.BaseSocketDropIpMembership}

<p><b>DEPRECATED </b>- Use DropIpMembership instead</p>

#### Request {#BaseNetworkSocket.BaseSocketDropIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketDropIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketDropIpMembership_Result'>BaseNetworkSocket_BaseSocketDropIpMembership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketDropIpv6Membership {#BaseNetworkSocket.BaseSocketDropIpv6Membership}

<p><b>DEPRECATED </b>- Use DropIpv6Membership instead</p>

#### Request {#BaseNetworkSocket.BaseSocketDropIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketDropIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketDropIpv6Membership_Result'>BaseNetworkSocket_BaseSocketDropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpMulticastInterface {#BaseNetworkSocket.BaseSocketGetIpMulticastInterface}

<p><b>DEPRECATED </b>- Use GetIpMulticastInterface instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpMulticastInterface_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Result'>BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpMulticastLoopback {#BaseNetworkSocket.BaseSocketGetIpMulticastLoopback}

<p><b>DEPRECATED </b>- Use GetIpMulticastLoopback instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpMulticastLoopback_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Result'>BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpMulticastTtl {#BaseNetworkSocket.BaseSocketGetIpMulticastTtl}

<p><b>DEPRECATED </b>- Use GetIpMulticastTtl instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpMulticastTtl_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Result'>BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpPacketInfo {#BaseNetworkSocket.BaseSocketGetIpPacketInfo}

<p><b>DEPRECATED </b>- Use GetIpPacketInfo instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpPacketInfo_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpPacketInfo_Result'>BaseNetworkSocket_BaseSocketGetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpReceiveTypeOfService {#BaseNetworkSocket.BaseSocketGetIpReceiveTypeOfService}

<p><b>DEPRECATED </b>- Use GetIpReceiveTypeOfService instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpReceiveTypeOfService_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Result'>BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpTtl {#BaseNetworkSocket.BaseSocketGetIpTtl}

<p><b>DEPRECATED </b>- Use GetIpTtl instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpTtl_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpTtl_Result'>BaseNetworkSocket_BaseSocketGetIpTtl_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpTypeOfService {#BaseNetworkSocket.BaseSocketGetIpTypeOfService}

<p><b>DEPRECATED </b>- Use GetIpTypeOfService instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpTypeOfService_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpTypeOfService_Result'>BaseNetworkSocket_BaseSocketGetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6MulticastHops {#BaseNetworkSocket.BaseSocketGetIpv6MulticastHops}

<p><b>DEPRECATED </b>- Use GetIpv6MulticastHops instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpv6MulticastHops_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Result'>BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6MulticastInterface {#BaseNetworkSocket.BaseSocketGetIpv6MulticastInterface}

<p><b>DEPRECATED </b>- Use GetIpv6MulticastInterface instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpv6MulticastInterface_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Result'>BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6MulticastLoopback {#BaseNetworkSocket.BaseSocketGetIpv6MulticastLoopback}

<p><b>DEPRECATED </b>- Use GetIpv6MulticastLoopback instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpv6MulticastLoopback_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Result'>BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6Only {#BaseNetworkSocket.BaseSocketGetIpv6Only}

<p><b>DEPRECATED </b>- Use GetIpv6Only instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpv6Only_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6Only_Result'>BaseNetworkSocket_BaseSocketGetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6ReceiveTrafficClass {#BaseNetworkSocket.BaseSocketGetIpv6ReceiveTrafficClass}

<p><b>DEPRECATED </b>- Use GetIpv6ReceiveTrafficClass instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpv6ReceiveTrafficClass_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6TrafficClass {#BaseNetworkSocket.BaseSocketGetIpv6TrafficClass}

<p><b>DEPRECATED </b>- Use GetIpv6TrafficClass instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetIpv6TrafficClass_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Result'>BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetPeerName {#BaseNetworkSocket.BaseSocketGetPeerName}

<p><b>DEPRECATED </b>- Use GetPeerName instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetPeerName_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetPeerName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetPeerName_Result'>BaseNetworkSocket_BaseSocketGetPeerName_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetSockName {#BaseNetworkSocket.BaseSocketGetSockName}

<p><b>DEPRECATED </b>- Use GetSockName instead</p>

#### Request {#BaseNetworkSocket.BaseSocketGetSockName_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.BaseSocketGetSockName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetSockName_Result'>BaseNetworkSocket_BaseSocketGetSockName_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpMulticastInterface {#BaseNetworkSocket.BaseSocketSetIpMulticastInterface}

<p><b>DEPRECATED </b>- Use SetIpMulticastInterface instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpMulticastInterface_Request}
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


#### Response {#BaseNetworkSocket.BaseSocketSetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Result'>BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpMulticastLoopback {#BaseNetworkSocket.BaseSocketSetIpMulticastLoopback}

<p><b>DEPRECATED </b>- Use SetIpMulticastLoopback instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpMulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketSetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Result'>BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpMulticastTtl {#BaseNetworkSocket.BaseSocketSetIpMulticastTtl}

<p><b>DEPRECATED </b>- Use SetIpMulticastTtl instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpMulticastTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketSetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Result'>BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpPacketInfo {#BaseNetworkSocket.BaseSocketSetIpPacketInfo}

<p><b>DEPRECATED </b>- Use SetIpPacketInfo instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpPacketInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketSetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpPacketInfo_Result'>BaseNetworkSocket_BaseSocketSetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpReceiveTypeOfService {#BaseNetworkSocket.BaseSocketSetIpReceiveTypeOfService}

<p><b>DEPRECATED </b>- Use SetIpReceiveTypeOfService instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpReceiveTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketSetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Result'>BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpTtl {#BaseNetworkSocket.BaseSocketSetIpTtl}

<p><b>DEPRECATED </b>- Use SetIpTtl instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketSetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpTtl_Result'>BaseNetworkSocket_BaseSocketSetIpTtl_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpTypeOfService {#BaseNetworkSocket.BaseSocketSetIpTypeOfService}

<p><b>DEPRECATED </b>- Use SetIpTypeOfService instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketSetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpTypeOfService_Result'>BaseNetworkSocket_BaseSocketSetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6MulticastHops {#BaseNetworkSocket.BaseSocketSetIpv6MulticastHops}

<p><b>DEPRECATED </b>- Use SetIpv6MulticastHops instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpv6MulticastHops_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketSetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Result'>BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6MulticastInterface {#BaseNetworkSocket.BaseSocketSetIpv6MulticastInterface}

<p><b>DEPRECATED </b>- Use SetIpv6MulticastInterface instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpv6MulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketSetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Result'>BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6MulticastLoopback {#BaseNetworkSocket.BaseSocketSetIpv6MulticastLoopback}

<p><b>DEPRECATED </b>- Use SetIpv6MulticastLoopback instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpv6MulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketSetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Result'>BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6Only {#BaseNetworkSocket.BaseSocketSetIpv6Only}

<p><b>DEPRECATED </b>- Use SetIpv6Only instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpv6Only_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketSetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6Only_Result'>BaseNetworkSocket_BaseSocketSetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6ReceiveTrafficClass {#BaseNetworkSocket.BaseSocketSetIpv6ReceiveTrafficClass}

<p><b>DEPRECATED </b>- Use SetIpv6ReceiveTrafficClass instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpv6ReceiveTrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketSetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6TrafficClass {#BaseNetworkSocket.BaseSocketSetIpv6TrafficClass}

<p><b>DEPRECATED </b>- Use SetIpv6TrafficClass instead</p>

#### Request {#BaseNetworkSocket.BaseSocketSetIpv6TrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketSetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Result'>BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### BaseSocketShutdown {#BaseNetworkSocket.BaseSocketShutdown}

<p><b>DEPRECATED </b>- Use Shutdown instead</p>

#### Request {#BaseNetworkSocket.BaseSocketShutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketShutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketShutdown_Result'>BaseNetworkSocket_BaseSocketShutdown_Result</a></code>
            </td>
        </tr></table>

### BaseSocketShutdown2 {#BaseNetworkSocket.BaseSocketShutdown2}

<p><b>DEPRECATED </b>- Use Shutdown instead</p>

#### Request {#BaseNetworkSocket.BaseSocketShutdown2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.BaseSocketShutdown2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketShutdown2_Result'>BaseNetworkSocket_BaseSocketShutdown2_Result</a></code>
            </td>
        </tr></table>

### Bind {#BaseNetworkSocket.Bind}

<p>Sets the local address used for the socket.</p>


#### Request {#BaseNetworkSocket.Bind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.Bind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_Bind_Result'>BaseNetworkSocket_Bind_Result</a></code>
            </td>
        </tr></table>

### Clone {#BaseNetworkSocket.Clone}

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


#### Request {#BaseNetworkSocket.Clone_Request}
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



### Close {#BaseNetworkSocket.Close}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseNetworkSocket.Close_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Close2 {#BaseNetworkSocket.Close2}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseNetworkSocket.Close2_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_Close2_Result'>Node_Close2_Result</a></code>
            </td>
        </tr></table>

### Connect {#BaseNetworkSocket.Connect}

<p>Initiates a connection to a remote address.</p>


#### Request {#BaseNetworkSocket.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_Connect_Result'>BaseNetworkSocket_Connect_Result</a></code>
            </td>
        </tr></table>

### Describe {#BaseNetworkSocket.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseNetworkSocket.Describe_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Describe2 {#BaseNetworkSocket.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseNetworkSocket.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### Disconnect {#BaseNetworkSocket.Disconnect}

<p>Clears connection information from this socket.</p>


#### Request {#BaseNetworkSocket.Disconnect_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.Disconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_Disconnect_Result'>BaseNetworkSocket_Disconnect_Result</a></code>
            </td>
        </tr></table>

### DropIpMembership {#BaseNetworkSocket.DropIpMembership}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_DROP_MEMBERSHIP</code></p>


#### Request {#BaseNetworkSocket.DropIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.DropIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_DropIpMembership_Result'>BaseNetworkSocket_DropIpMembership_Result</a></code>
            </td>
        </tr></table>

### DropIpv6Membership {#BaseNetworkSocket.DropIpv6Membership}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_DROP_MEMBERSHIP</code>.</p>


#### Request {#BaseNetworkSocket.DropIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.DropIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_DropIpv6Membership_Result'>BaseNetworkSocket_DropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### GetAcceptConn {#BaseNetworkSocket.GetAcceptConn}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ACCEPTCONN</code>.</p>


#### Request {#BaseNetworkSocket.GetAcceptConn_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetAcceptConn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetAcceptConn_Result'>BaseSocket_GetAcceptConn_Result</a></code>
            </td>
        </tr></table>

### GetAttr {#BaseNetworkSocket.GetAttr}

<p>Acquires information about the node.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseNetworkSocket.GetAttr_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetAttr_Response}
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

### GetAttributes {#BaseNetworkSocket.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#BaseNetworkSocket.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_GetAttributes_Result'>Node_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetBindToDevice {#BaseNetworkSocket.GetBindToDevice}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#BaseNetworkSocket.GetBindToDevice_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetBindToDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBindToDevice_Result'>BaseSocket_GetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### GetBroadcast {#BaseNetworkSocket.GetBroadcast}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>


#### Request {#BaseNetworkSocket.GetBroadcast_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetBroadcast_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBroadcast_Result'>BaseSocket_GetBroadcast_Result</a></code>
            </td>
        </tr></table>

### GetError {#BaseNetworkSocket.GetError}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ERROR</code>.
Returns the last error if there is an error set on the socket.</p>


#### Request {#BaseNetworkSocket.GetError_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetError_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetError_Result'>BaseSocket_GetError_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastInterface {#BaseNetworkSocket.GetIpMulticastInterface}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>


#### Request {#BaseNetworkSocket.GetIpMulticastInterface_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpMulticastInterface_Result'>BaseNetworkSocket_GetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastLoopback {#BaseNetworkSocket.GetIpMulticastLoopback}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>


#### Request {#BaseNetworkSocket.GetIpMulticastLoopback_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpMulticastLoopback_Result'>BaseNetworkSocket_GetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastTtl {#BaseNetworkSocket.GetIpMulticastTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>


#### Request {#BaseNetworkSocket.GetIpMulticastTtl_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpMulticastTtl_Result'>BaseNetworkSocket_GetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpPacketInfo {#BaseNetworkSocket.GetIpPacketInfo}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>


#### Request {#BaseNetworkSocket.GetIpPacketInfo_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpPacketInfo_Result'>BaseNetworkSocket_GetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpReceiveTypeOfService {#BaseNetworkSocket.GetIpReceiveTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>


#### Request {#BaseNetworkSocket.GetIpReceiveTypeOfService_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpReceiveTypeOfService_Result'>BaseNetworkSocket_GetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpTtl {#BaseNetworkSocket.GetIpTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>


#### Request {#BaseNetworkSocket.GetIpTtl_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpTtl_Result'>BaseNetworkSocket_GetIpTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpTypeOfService {#BaseNetworkSocket.GetIpTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>


#### Request {#BaseNetworkSocket.GetIpTypeOfService_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpTypeOfService_Result'>BaseNetworkSocket_GetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastHops {#BaseNetworkSocket.GetIpv6MulticastHops}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>


#### Request {#BaseNetworkSocket.GetIpv6MulticastHops_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6MulticastHops_Result'>BaseNetworkSocket_GetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastInterface {#BaseNetworkSocket.GetIpv6MulticastInterface}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>


#### Request {#BaseNetworkSocket.GetIpv6MulticastInterface_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6MulticastInterface_Result'>BaseNetworkSocket_GetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastLoopback {#BaseNetworkSocket.GetIpv6MulticastLoopback}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>


#### Request {#BaseNetworkSocket.GetIpv6MulticastLoopback_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6MulticastLoopback_Result'>BaseNetworkSocket_GetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpv6Only {#BaseNetworkSocket.GetIpv6Only}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>


#### Request {#BaseNetworkSocket.GetIpv6Only_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6Only_Result'>BaseNetworkSocket_GetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### GetIpv6ReceiveTrafficClass {#BaseNetworkSocket.GetIpv6ReceiveTrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>


#### Request {#BaseNetworkSocket.GetIpv6ReceiveTrafficClass_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetIpv6TrafficClass {#BaseNetworkSocket.GetIpv6TrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code>.</p>


#### Request {#BaseNetworkSocket.GetIpv6TrafficClass_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6TrafficClass_Result'>BaseNetworkSocket_GetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetKeepAlive {#BaseNetworkSocket.GetKeepAlive}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>


#### Request {#BaseNetworkSocket.GetKeepAlive_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetKeepAlive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetKeepAlive_Result'>BaseSocket_GetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### GetLinger {#BaseNetworkSocket.GetLinger}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>


#### Request {#BaseNetworkSocket.GetLinger_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetLinger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetLinger_Result'>BaseSocket_GetLinger_Result</a></code>
            </td>
        </tr></table>

### GetNoCheck {#BaseNetworkSocket.GetNoCheck}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>


#### Request {#BaseNetworkSocket.GetNoCheck_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetNoCheck_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetNoCheck_Result'>BaseSocket_GetNoCheck_Result</a></code>
            </td>
        </tr></table>

### GetOutOfBandInline {#BaseNetworkSocket.GetOutOfBandInline}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>


#### Request {#BaseNetworkSocket.GetOutOfBandInline_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetOutOfBandInline_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetOutOfBandInline_Result'>BaseSocket_GetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### GetPeerName {#BaseNetworkSocket.GetPeerName}

<p>Retrieves the remote socket address.</p>


#### Request {#BaseNetworkSocket.GetPeerName_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetPeerName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetPeerName_Result'>BaseNetworkSocket_GetPeerName_Result</a></code>
            </td>
        </tr></table>

### GetReceiveBuffer {#BaseNetworkSocket.GetReceiveBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>


#### Request {#BaseNetworkSocket.GetReceiveBuffer_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetReceiveBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReceiveBuffer_Result'>BaseSocket_GetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### GetReuseAddress {#BaseNetworkSocket.GetReuseAddress}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>


#### Request {#BaseNetworkSocket.GetReuseAddress_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetReuseAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReuseAddress_Result'>BaseSocket_GetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### GetReusePort {#BaseNetworkSocket.GetReusePort}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>


#### Request {#BaseNetworkSocket.GetReusePort_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetReusePort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReusePort_Result'>BaseSocket_GetReusePort_Result</a></code>
            </td>
        </tr></table>

### GetSendBuffer {#BaseNetworkSocket.GetSendBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>


#### Request {#BaseNetworkSocket.GetSendBuffer_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetSendBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSendBuffer_Result'>BaseSocket_GetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### GetSockName {#BaseNetworkSocket.GetSockName}

<p>Retrieves the local socket address.</p>


#### Request {#BaseNetworkSocket.GetSockName_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetSockName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetSockName_Result'>BaseNetworkSocket_GetSockName_Result</a></code>
            </td>
        </tr></table>

### GetTimestamp {#BaseNetworkSocket.GetTimestamp}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>


#### Request {#BaseNetworkSocket.GetTimestamp_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.GetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetTimestamp_Result'>BaseSocket_GetTimestamp_Result</a></code>
            </td>
        </tr></table>

### IoToIo2Placeholder {#BaseNetworkSocket.IoToIo2Placeholder}

<p>This message should never be sent or received.</p>
<p>This declaration exists to let keep the Rust bindings compiling as we add and remove
transitional elements from the fuchsia.io protocols. Without this declaration, the
users of the Rust bindings fail to compile when there aren't any transitional protocol
elements.</p>
<p><b>DEPRECATED </b></p>

#### Request {#BaseNetworkSocket.IoToIo2Placeholder_Request}
&lt;EMPTY&gt;



### NodeGetFlags {#BaseNetworkSocket.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#BaseNetworkSocket.NodeGetFlags_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.NodeGetFlags_Response}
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

### NodeSetFlags {#BaseNetworkSocket.NodeSetFlags}

<p>Changes the <code>Directory.Open</code> flags used to access the file.
Supported flags which can be turned on / off:</p>
<ul>
<li><code>OPEN_FLAG_APPEND</code></li>
</ul>
<p>This method does not require any rights.
This method has the same functionality as SetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#BaseNetworkSocket.NodeSetFlags_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.NodeSetFlags_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### OnConnectionInfo {#BaseNetworkSocket.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#BaseNetworkSocket.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### OnOpen {#BaseNetworkSocket.OnOpen}

<p>An event produced eagerly by a FIDL server if requested by <code>OPEN_FLAG_DESCRIBE</code>.</p>
<p>Indicates the success or failure of the open operation, and optionally describes the
object. If the status is <code>ZX_OK</code>, <code>info</code> contains descriptive information about the object
(the same as would be returned by <code>Describe</code>).</p>




#### Response {#BaseNetworkSocket.OnOpen_Response}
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

### Reopen {#BaseNetworkSocket.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#BaseNetworkSocket.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### SetAttr {#BaseNetworkSocket.SetAttr}

<p>Updates information about the node.
<code>flags</code> may be any of <code>NODE_ATTRIBUTE_FLAG_*</code>.</p>
<p>This method requires following rights: <code>OPEN_RIGHT_WRITABLE</code>, otherwise returns
<code>ZX_ERR_BAD_HANDLE</code>.</p>


#### Request {#BaseNetworkSocket.SetAttr_Request}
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


#### Response {#BaseNetworkSocket.SetAttr_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetBindToDevice {#BaseNetworkSocket.SetBindToDevice}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#BaseNetworkSocket.SetBindToDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#name'>name</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetBindToDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBindToDevice_Result'>BaseSocket_SetBindToDevice_Result</a></code>
            </td>
        </tr></table>

### SetBroadcast {#BaseNetworkSocket.SetBroadcast}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_BROADCAST</code>.</p>


#### Request {#BaseNetworkSocket.SetBroadcast_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetBroadcast_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBroadcast_Result'>BaseSocket_SetBroadcast_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastInterface {#BaseNetworkSocket.SetIpMulticastInterface}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_IF</code>.</p>


#### Request {#BaseNetworkSocket.SetIpMulticastInterface_Request}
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


#### Response {#BaseNetworkSocket.SetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpMulticastInterface_Result'>BaseNetworkSocket_SetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastLoopback {#BaseNetworkSocket.SetIpMulticastLoopback}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>


#### Request {#BaseNetworkSocket.SetIpMulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpMulticastLoopback_Result'>BaseNetworkSocket_SetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpMulticastTtl {#BaseNetworkSocket.SetIpMulticastTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>


#### Request {#BaseNetworkSocket.SetIpMulticastTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpMulticastTtl_Result'>BaseNetworkSocket_SetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpPacketInfo {#BaseNetworkSocket.SetIpPacketInfo}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>


#### Request {#BaseNetworkSocket.SetIpPacketInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpPacketInfo_Result'>BaseNetworkSocket_SetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### SetIpReceiveTypeOfService {#BaseNetworkSocket.SetIpReceiveTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>


#### Request {#BaseNetworkSocket.SetIpReceiveTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpReceiveTypeOfService_Result'>BaseNetworkSocket_SetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpTtl {#BaseNetworkSocket.SetIpTtl}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>


#### Request {#BaseNetworkSocket.SetIpTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpTtl_Result'>BaseNetworkSocket_SetIpTtl_Result</a></code>
            </td>
        </tr></table>

### SetIpTypeOfService {#BaseNetworkSocket.SetIpTypeOfService}

<p>Set <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>


#### Request {#BaseNetworkSocket.SetIpTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpTypeOfService_Result'>BaseNetworkSocket_SetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastHops {#BaseNetworkSocket.SetIpv6MulticastHops}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>


#### Request {#BaseNetworkSocket.SetIpv6MulticastHops_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6MulticastHops_Result'>BaseNetworkSocket_SetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastInterface {#BaseNetworkSocket.SetIpv6MulticastInterface}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>


#### Request {#BaseNetworkSocket.SetIpv6MulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6MulticastInterface_Result'>BaseNetworkSocket_SetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### SetIpv6MulticastLoopback {#BaseNetworkSocket.SetIpv6MulticastLoopback}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>


#### Request {#BaseNetworkSocket.SetIpv6MulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6MulticastLoopback_Result'>BaseNetworkSocket_SetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### SetIpv6Only {#BaseNetworkSocket.SetIpv6Only}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>


#### Request {#BaseNetworkSocket.SetIpv6Only_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6Only_Result'>BaseNetworkSocket_SetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### SetIpv6ReceiveTrafficClass {#BaseNetworkSocket.SetIpv6ReceiveTrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>


#### Request {#BaseNetworkSocket.SetIpv6ReceiveTrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetIpv6TrafficClass {#BaseNetworkSocket.SetIpv6TrafficClass}

<p>Set <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code></p>


#### Request {#BaseNetworkSocket.SetIpv6TrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6TrafficClass_Result'>BaseNetworkSocket_SetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### SetKeepAlive {#BaseNetworkSocket.SetKeepAlive}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>


#### Request {#BaseNetworkSocket.SetKeepAlive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetKeepAlive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetKeepAlive_Result'>BaseSocket_SetKeepAlive_Result</a></code>
            </td>
        </tr></table>

### SetLinger {#BaseNetworkSocket.SetLinger}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_LINGER</code>.</p>


#### Request {#BaseNetworkSocket.SetLinger_Request}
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


#### Response {#BaseNetworkSocket.SetLinger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetLinger_Result'>BaseSocket_SetLinger_Result</a></code>
            </td>
        </tr></table>

### SetNoCheck {#BaseNetworkSocket.SetNoCheck}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_NO_CHECK</code>.</p>


#### Request {#BaseNetworkSocket.SetNoCheck_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetNoCheck_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetNoCheck_Result'>BaseSocket_SetNoCheck_Result</a></code>
            </td>
        </tr></table>

### SetOutOfBandInline {#BaseNetworkSocket.SetOutOfBandInline}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_OOBINLINE</code>.</p>


#### Request {#BaseNetworkSocket.SetOutOfBandInline_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetOutOfBandInline_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetOutOfBandInline_Result'>BaseSocket_SetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### SetReceiveBuffer {#BaseNetworkSocket.SetReceiveBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>


#### Request {#BaseNetworkSocket.SetReceiveBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetReceiveBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReceiveBuffer_Result'>BaseSocket_SetReceiveBuffer_Result</a></code>
            </td>
        </tr></table>

### SetReuseAddress {#BaseNetworkSocket.SetReuseAddress}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEADDR</code>.</p>


#### Request {#BaseNetworkSocket.SetReuseAddress_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetReuseAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReuseAddress_Result'>BaseSocket_SetReuseAddress_Result</a></code>
            </td>
        </tr></table>

### SetReusePort {#BaseNetworkSocket.SetReusePort}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_REUSEPORT</code>.</p>


#### Request {#BaseNetworkSocket.SetReusePort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetReusePort_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReusePort_Result'>BaseSocket_SetReusePort_Result</a></code>
            </td>
        </tr></table>

### SetSendBuffer {#BaseNetworkSocket.SetSendBuffer}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_SNDBUF</code>.</p>


#### Request {#BaseNetworkSocket.SetSendBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetSendBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSendBuffer_Result'>BaseSocket_SetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### SetTimestamp {#BaseNetworkSocket.SetTimestamp}

<p>Set <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>


#### Request {#BaseNetworkSocket.SetTimestamp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.SetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetTimestamp_Result'>BaseSocket_SetTimestamp_Result</a></code>
            </td>
        </tr></table>

### Shutdown {#BaseNetworkSocket.Shutdown}

<p>Shuts down part of the socket.</p>


#### Request {#BaseNetworkSocket.Shutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.Shutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_Shutdown_Result'>BaseNetworkSocket_Shutdown_Result</a></code>
            </td>
        </tr></table>

### Shutdown2 {#BaseNetworkSocket.Shutdown2}

<p><b>DEPRECATED </b>- Use Shutdown instead</p>

#### Request {#BaseNetworkSocket.Shutdown2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.Shutdown2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_Shutdown2_Result'>BaseNetworkSocket_Shutdown2_Result</a></code>
            </td>
        </tr></table>

### Sync {#BaseNetworkSocket.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseNetworkSocket.Sync_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync2 {#BaseNetworkSocket.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseNetworkSocket.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#BaseNetworkSocket.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_Sync2_Result'>Node_Sync2_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#BaseNetworkSocket.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#BaseNetworkSocket.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#BaseNetworkSocket.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_UpdateAttributes_Result'>Node_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

## BaseSocket {#BaseSocket}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=21)*

<p>A socket.</p>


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
&lt;EMPTY&gt;


#### Response {#BaseSocket.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Close2 {#BaseSocket.Close2}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseSocket.Close2_Request}
&lt;EMPTY&gt;


#### Response {#BaseSocket.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_Close2_Result'>Node_Close2_Result</a></code>
            </td>
        </tr></table>

### Describe {#BaseSocket.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseSocket.Describe_Request}
&lt;EMPTY&gt;


#### Response {#BaseSocket.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Describe2 {#BaseSocket.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseSocket.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### GetAcceptConn {#BaseSocket.GetAcceptConn}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ACCEPTCONN</code>.</p>


#### Request {#BaseSocket.GetAcceptConn_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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

### GetAttributes {#BaseSocket.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#BaseSocket.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_GetAttributes_Result'>Node_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetBindToDevice {#BaseSocket.GetBindToDevice}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#BaseSocket.GetBindToDevice_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


#### Response {#BaseSocket.GetError_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetError_Result'>BaseSocket_GetError_Result</a></code>
            </td>
        </tr></table>

### GetKeepAlive {#BaseSocket.GetKeepAlive}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>


#### Request {#BaseSocket.GetKeepAlive_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


#### Response {#BaseSocket.GetOutOfBandInline_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetOutOfBandInline_Result'>BaseSocket_GetOutOfBandInline_Result</a></code>
            </td>
        </tr></table>

### GetReceiveBuffer {#BaseSocket.GetReceiveBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>


#### Request {#BaseSocket.GetReceiveBuffer_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


#### Response {#BaseSocket.GetSendBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSendBuffer_Result'>BaseSocket_GetSendBuffer_Result</a></code>
            </td>
        </tr></table>

### GetTimestamp {#BaseSocket.GetTimestamp}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>


#### Request {#BaseSocket.GetTimestamp_Request}
&lt;EMPTY&gt;


#### Response {#BaseSocket.GetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetTimestamp_Result'>BaseSocket_GetTimestamp_Result</a></code>
            </td>
        </tr></table>

### IoToIo2Placeholder {#BaseSocket.IoToIo2Placeholder}

<p>This message should never be sent or received.</p>
<p>This declaration exists to let keep the Rust bindings compiling as we add and remove
transitional elements from the fuchsia.io protocols. Without this declaration, the
users of the Rust bindings fail to compile when there aren't any transitional protocol
elements.</p>
<p><b>DEPRECATED </b></p>

#### Request {#BaseSocket.IoToIo2Placeholder_Request}
&lt;EMPTY&gt;



### NodeGetFlags {#BaseSocket.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#BaseSocket.NodeGetFlags_Request}
&lt;EMPTY&gt;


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

### OnConnectionInfo {#BaseSocket.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#BaseSocket.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfo'>ConnectionInfo</a></code>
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

### Reopen {#BaseSocket.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#BaseSocket.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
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

### Sync {#BaseSocket.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseSocket.Sync_Request}
&lt;EMPTY&gt;


#### Response {#BaseSocket.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync2 {#BaseSocket.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#BaseSocket.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#BaseSocket.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_Sync2_Result'>Node_Sync2_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#BaseSocket.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#BaseSocket.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#BaseSocket.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_UpdateAttributes_Result'>Node_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

## DatagramSocket {#DatagramSocket}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=631)*

<p>A datagram socket.</p>
<p>This type's <a class='link' href='../fuchsia.io.Node/'>fuchsia.io.Node</a>/<a class='link' href='../fuchsia.io.Node/#Describe'>Describe</a> method returns an eventpair which
is used to signal additional information about the state of the socket such
as readiness or shutdown-ness.</p>
<p>All methods on this type are nonblocking; their exact behaviors match their
Linux counterparts.</p>
<p><em>Warning:</em> This protocol is not yet ready for direct use by clients.
Instead, clients should use the BSD sockets API to interact with sockets.
We plan to change this protocol substantially and clients that couple
directly to this protocol will make those changes more difficult.</p>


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
                <code><a class='link' href='#BaseNetworkSocket_AddIpMembership_Result'>BaseNetworkSocket_AddIpMembership_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_AddIpv6Membership_Result'>BaseNetworkSocket_AddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketAddIpMembership {#DatagramSocket.BaseSocketAddIpMembership}

<p><b>DEPRECATED </b>- Use AddIpMembership instead</p>

#### Request {#DatagramSocket.BaseSocketAddIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketAddIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketAddIpMembership_Result'>BaseNetworkSocket_BaseSocketAddIpMembership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketAddIpv6Membership {#DatagramSocket.BaseSocketAddIpv6Membership}

<p><b>DEPRECATED </b>- Use AddIpv6Membership instead</p>

#### Request {#DatagramSocket.BaseSocketAddIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketAddIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketAddIpv6Membership_Result'>BaseNetworkSocket_BaseSocketAddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketBind {#DatagramSocket.BaseSocketBind}

<p><b>DEPRECATED </b>- Use Bind instead</p>

#### Request {#DatagramSocket.BaseSocketBind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketBind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketBind_Result'>BaseNetworkSocket_BaseSocketBind_Result</a></code>
            </td>
        </tr></table>

### BaseSocketConnect {#DatagramSocket.BaseSocketConnect}

<p><b>DEPRECATED </b>- Use Connect instead</p>

#### Request {#DatagramSocket.BaseSocketConnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketConnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketConnect_Result'>BaseNetworkSocket_BaseSocketConnect_Result</a></code>
            </td>
        </tr></table>

### BaseSocketDisconnect {#DatagramSocket.BaseSocketDisconnect}

<p><b>DEPRECATED </b>- Use Disconnect instead</p>

#### Request {#DatagramSocket.BaseSocketDisconnect_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketDisconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketDisconnect_Result'>BaseNetworkSocket_BaseSocketDisconnect_Result</a></code>
            </td>
        </tr></table>

### BaseSocketDropIpMembership {#DatagramSocket.BaseSocketDropIpMembership}

<p><b>DEPRECATED </b>- Use DropIpMembership instead</p>

#### Request {#DatagramSocket.BaseSocketDropIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketDropIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketDropIpMembership_Result'>BaseNetworkSocket_BaseSocketDropIpMembership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketDropIpv6Membership {#DatagramSocket.BaseSocketDropIpv6Membership}

<p><b>DEPRECATED </b>- Use DropIpv6Membership instead</p>

#### Request {#DatagramSocket.BaseSocketDropIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketDropIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketDropIpv6Membership_Result'>BaseNetworkSocket_BaseSocketDropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpMulticastInterface {#DatagramSocket.BaseSocketGetIpMulticastInterface}

<p><b>DEPRECATED </b>- Use GetIpMulticastInterface instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpMulticastInterface_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Result'>BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpMulticastLoopback {#DatagramSocket.BaseSocketGetIpMulticastLoopback}

<p><b>DEPRECATED </b>- Use GetIpMulticastLoopback instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpMulticastLoopback_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Result'>BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpMulticastTtl {#DatagramSocket.BaseSocketGetIpMulticastTtl}

<p><b>DEPRECATED </b>- Use GetIpMulticastTtl instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpMulticastTtl_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Result'>BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpPacketInfo {#DatagramSocket.BaseSocketGetIpPacketInfo}

<p><b>DEPRECATED </b>- Use GetIpPacketInfo instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpPacketInfo_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpPacketInfo_Result'>BaseNetworkSocket_BaseSocketGetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpReceiveTypeOfService {#DatagramSocket.BaseSocketGetIpReceiveTypeOfService}

<p><b>DEPRECATED </b>- Use GetIpReceiveTypeOfService instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpReceiveTypeOfService_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Result'>BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpTtl {#DatagramSocket.BaseSocketGetIpTtl}

<p><b>DEPRECATED </b>- Use GetIpTtl instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpTtl_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpTtl_Result'>BaseNetworkSocket_BaseSocketGetIpTtl_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpTypeOfService {#DatagramSocket.BaseSocketGetIpTypeOfService}

<p><b>DEPRECATED </b>- Use GetIpTypeOfService instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpTypeOfService_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpTypeOfService_Result'>BaseNetworkSocket_BaseSocketGetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6MulticastHops {#DatagramSocket.BaseSocketGetIpv6MulticastHops}

<p><b>DEPRECATED </b>- Use GetIpv6MulticastHops instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpv6MulticastHops_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Result'>BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6MulticastInterface {#DatagramSocket.BaseSocketGetIpv6MulticastInterface}

<p><b>DEPRECATED </b>- Use GetIpv6MulticastInterface instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpv6MulticastInterface_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Result'>BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6MulticastLoopback {#DatagramSocket.BaseSocketGetIpv6MulticastLoopback}

<p><b>DEPRECATED </b>- Use GetIpv6MulticastLoopback instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpv6MulticastLoopback_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Result'>BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6Only {#DatagramSocket.BaseSocketGetIpv6Only}

<p><b>DEPRECATED </b>- Use GetIpv6Only instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpv6Only_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6Only_Result'>BaseNetworkSocket_BaseSocketGetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6ReceiveTrafficClass {#DatagramSocket.BaseSocketGetIpv6ReceiveTrafficClass}

<p><b>DEPRECATED </b>- Use GetIpv6ReceiveTrafficClass instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpv6ReceiveTrafficClass_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6TrafficClass {#DatagramSocket.BaseSocketGetIpv6TrafficClass}

<p><b>DEPRECATED </b>- Use GetIpv6TrafficClass instead</p>

#### Request {#DatagramSocket.BaseSocketGetIpv6TrafficClass_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Result'>BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetPeerName {#DatagramSocket.BaseSocketGetPeerName}

<p><b>DEPRECATED </b>- Use GetPeerName instead</p>

#### Request {#DatagramSocket.BaseSocketGetPeerName_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetPeerName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetPeerName_Result'>BaseNetworkSocket_BaseSocketGetPeerName_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetSockName {#DatagramSocket.BaseSocketGetSockName}

<p><b>DEPRECATED </b>- Use GetSockName instead</p>

#### Request {#DatagramSocket.BaseSocketGetSockName_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.BaseSocketGetSockName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetSockName_Result'>BaseNetworkSocket_BaseSocketGetSockName_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpMulticastInterface {#DatagramSocket.BaseSocketSetIpMulticastInterface}

<p><b>DEPRECATED </b>- Use SetIpMulticastInterface instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpMulticastInterface_Request}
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


#### Response {#DatagramSocket.BaseSocketSetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Result'>BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpMulticastLoopback {#DatagramSocket.BaseSocketSetIpMulticastLoopback}

<p><b>DEPRECATED </b>- Use SetIpMulticastLoopback instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpMulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketSetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Result'>BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpMulticastTtl {#DatagramSocket.BaseSocketSetIpMulticastTtl}

<p><b>DEPRECATED </b>- Use SetIpMulticastTtl instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpMulticastTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketSetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Result'>BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpPacketInfo {#DatagramSocket.BaseSocketSetIpPacketInfo}

<p><b>DEPRECATED </b>- Use SetIpPacketInfo instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpPacketInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketSetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpPacketInfo_Result'>BaseNetworkSocket_BaseSocketSetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpReceiveTypeOfService {#DatagramSocket.BaseSocketSetIpReceiveTypeOfService}

<p><b>DEPRECATED </b>- Use SetIpReceiveTypeOfService instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpReceiveTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketSetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Result'>BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpTtl {#DatagramSocket.BaseSocketSetIpTtl}

<p><b>DEPRECATED </b>- Use SetIpTtl instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketSetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpTtl_Result'>BaseNetworkSocket_BaseSocketSetIpTtl_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpTypeOfService {#DatagramSocket.BaseSocketSetIpTypeOfService}

<p><b>DEPRECATED </b>- Use SetIpTypeOfService instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketSetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpTypeOfService_Result'>BaseNetworkSocket_BaseSocketSetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6MulticastHops {#DatagramSocket.BaseSocketSetIpv6MulticastHops}

<p><b>DEPRECATED </b>- Use SetIpv6MulticastHops instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpv6MulticastHops_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketSetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Result'>BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6MulticastInterface {#DatagramSocket.BaseSocketSetIpv6MulticastInterface}

<p><b>DEPRECATED </b>- Use SetIpv6MulticastInterface instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpv6MulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketSetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Result'>BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6MulticastLoopback {#DatagramSocket.BaseSocketSetIpv6MulticastLoopback}

<p><b>DEPRECATED </b>- Use SetIpv6MulticastLoopback instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpv6MulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketSetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Result'>BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6Only {#DatagramSocket.BaseSocketSetIpv6Only}

<p><b>DEPRECATED </b>- Use SetIpv6Only instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpv6Only_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketSetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6Only_Result'>BaseNetworkSocket_BaseSocketSetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6ReceiveTrafficClass {#DatagramSocket.BaseSocketSetIpv6ReceiveTrafficClass}

<p><b>DEPRECATED </b>- Use SetIpv6ReceiveTrafficClass instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpv6ReceiveTrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketSetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6TrafficClass {#DatagramSocket.BaseSocketSetIpv6TrafficClass}

<p><b>DEPRECATED </b>- Use SetIpv6TrafficClass instead</p>

#### Request {#DatagramSocket.BaseSocketSetIpv6TrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketSetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Result'>BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### BaseSocketShutdown {#DatagramSocket.BaseSocketShutdown}

<p><b>DEPRECATED </b>- Use Shutdown instead</p>

#### Request {#DatagramSocket.BaseSocketShutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketShutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketShutdown_Result'>BaseNetworkSocket_BaseSocketShutdown_Result</a></code>
            </td>
        </tr></table>

### BaseSocketShutdown2 {#DatagramSocket.BaseSocketShutdown2}

<p><b>DEPRECATED </b>- Use Shutdown instead</p>

#### Request {#DatagramSocket.BaseSocketShutdown2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.BaseSocketShutdown2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketShutdown2_Result'>BaseNetworkSocket_BaseSocketShutdown2_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_Bind_Result'>BaseNetworkSocket_Bind_Result</a></code>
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
&lt;EMPTY&gt;


#### Response {#DatagramSocket.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Close2 {#DatagramSocket.Close2}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#DatagramSocket.Close2_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_Close2_Result'>Node_Close2_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_Connect_Result'>BaseNetworkSocket_Connect_Result</a></code>
            </td>
        </tr></table>

### Describe {#DatagramSocket.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#DatagramSocket.Describe_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Describe2 {#DatagramSocket.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#DatagramSocket.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### Disconnect {#DatagramSocket.Disconnect}

<p>Clears connection information from this socket.</p>


#### Request {#DatagramSocket.Disconnect_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.Disconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_Disconnect_Result'>BaseNetworkSocket_Disconnect_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_DropIpMembership_Result'>BaseNetworkSocket_DropIpMembership_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_DropIpv6Membership_Result'>BaseNetworkSocket_DropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### GetAcceptConn {#DatagramSocket.GetAcceptConn}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ACCEPTCONN</code>.</p>


#### Request {#DatagramSocket.GetAcceptConn_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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

### GetAttributes {#DatagramSocket.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#DatagramSocket.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_GetAttributes_Result'>Node_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetBindToDevice {#DatagramSocket.GetBindToDevice}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#DatagramSocket.GetBindToDevice_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpMulticastInterface_Result'>BaseNetworkSocket_GetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastLoopback {#DatagramSocket.GetIpMulticastLoopback}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>


#### Request {#DatagramSocket.GetIpMulticastLoopback_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpMulticastLoopback_Result'>BaseNetworkSocket_GetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastTtl {#DatagramSocket.GetIpMulticastTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>


#### Request {#DatagramSocket.GetIpMulticastTtl_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpMulticastTtl_Result'>BaseNetworkSocket_GetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpPacketInfo {#DatagramSocket.GetIpPacketInfo}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>


#### Request {#DatagramSocket.GetIpPacketInfo_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpPacketInfo_Result'>BaseNetworkSocket_GetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpReceiveTypeOfService {#DatagramSocket.GetIpReceiveTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>


#### Request {#DatagramSocket.GetIpReceiveTypeOfService_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpReceiveTypeOfService_Result'>BaseNetworkSocket_GetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpTtl {#DatagramSocket.GetIpTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>


#### Request {#DatagramSocket.GetIpTtl_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpTtl_Result'>BaseNetworkSocket_GetIpTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpTypeOfService {#DatagramSocket.GetIpTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>


#### Request {#DatagramSocket.GetIpTypeOfService_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpTypeOfService_Result'>BaseNetworkSocket_GetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastHops {#DatagramSocket.GetIpv6MulticastHops}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>


#### Request {#DatagramSocket.GetIpv6MulticastHops_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6MulticastHops_Result'>BaseNetworkSocket_GetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastInterface {#DatagramSocket.GetIpv6MulticastInterface}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>


#### Request {#DatagramSocket.GetIpv6MulticastInterface_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6MulticastInterface_Result'>BaseNetworkSocket_GetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastLoopback {#DatagramSocket.GetIpv6MulticastLoopback}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>


#### Request {#DatagramSocket.GetIpv6MulticastLoopback_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6MulticastLoopback_Result'>BaseNetworkSocket_GetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpv6Only {#DatagramSocket.GetIpv6Only}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>


#### Request {#DatagramSocket.GetIpv6Only_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6Only_Result'>BaseNetworkSocket_GetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### GetIpv6ReceiveTrafficClass {#DatagramSocket.GetIpv6ReceiveTrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>


#### Request {#DatagramSocket.GetIpv6ReceiveTrafficClass_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetIpv6TrafficClass {#DatagramSocket.GetIpv6TrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code>.</p>


#### Request {#DatagramSocket.GetIpv6TrafficClass_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6TrafficClass_Result'>BaseNetworkSocket_GetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetKeepAlive {#DatagramSocket.GetKeepAlive}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>


#### Request {#DatagramSocket.GetKeepAlive_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetPeerName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetPeerName_Result'>BaseNetworkSocket_GetPeerName_Result</a></code>
            </td>
        </tr></table>

### GetReceiveBuffer {#DatagramSocket.GetReceiveBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>


#### Request {#DatagramSocket.GetReceiveBuffer_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetSockName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetSockName_Result'>BaseNetworkSocket_GetSockName_Result</a></code>
            </td>
        </tr></table>

### GetTimestamp {#DatagramSocket.GetTimestamp}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code>.</p>


#### Request {#DatagramSocket.GetTimestamp_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.GetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetTimestamp_Result'>BaseSocket_GetTimestamp_Result</a></code>
            </td>
        </tr></table>

### IoToIo2Placeholder {#DatagramSocket.IoToIo2Placeholder}

<p>This message should never be sent or received.</p>
<p>This declaration exists to let keep the Rust bindings compiling as we add and remove
transitional elements from the fuchsia.io protocols. Without this declaration, the
users of the Rust bindings fail to compile when there aren't any transitional protocol
elements.</p>
<p><b>DEPRECATED </b></p>

#### Request {#DatagramSocket.IoToIo2Placeholder_Request}
&lt;EMPTY&gt;



### NodeGetFlags {#DatagramSocket.NodeGetFlags}

<p>Acquires the <code>Directory.Open</code> rights and flags used to access this file.</p>
<p>This method does not require any rights.
This method has the same functionality as GetFlags for File and is
meant as an in-progress replacement.</p>


#### Request {#DatagramSocket.NodeGetFlags_Request}
&lt;EMPTY&gt;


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

### OnConnectionInfo {#DatagramSocket.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#DatagramSocket.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfo'>ConnectionInfo</a></code>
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

### Reopen {#DatagramSocket.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#DatagramSocket.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### SendMsg {#DatagramSocket.SendMsg}

<p>Sends a message on the socket.</p>
<ul>
<li>request <code>addr</code> the address to send the message to. If unset, will
send to the connected peer.</li>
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
                <code><a class='link' href='#DatagramSocketSendControlData'>DatagramSocketSendControlData</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpMulticastInterface_Result'>BaseNetworkSocket_SetIpMulticastInterface_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpMulticastLoopback_Result'>BaseNetworkSocket_SetIpMulticastLoopback_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpMulticastTtl_Result'>BaseNetworkSocket_SetIpMulticastTtl_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpPacketInfo_Result'>BaseNetworkSocket_SetIpPacketInfo_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpReceiveTypeOfService_Result'>BaseNetworkSocket_SetIpReceiveTypeOfService_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpTtl_Result'>BaseNetworkSocket_SetIpTtl_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpTypeOfService_Result'>BaseNetworkSocket_SetIpTypeOfService_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6MulticastHops_Result'>BaseNetworkSocket_SetIpv6MulticastHops_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6MulticastInterface_Result'>BaseNetworkSocket_SetIpv6MulticastInterface_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6MulticastLoopback_Result'>BaseNetworkSocket_SetIpv6MulticastLoopback_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6Only_Result'>BaseNetworkSocket_SetIpv6Only_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6TrafficClass_Result'>BaseNetworkSocket_SetIpv6TrafficClass_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_Shutdown_Result'>BaseNetworkSocket_Shutdown_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_Shutdown2_Result'>BaseNetworkSocket_Shutdown2_Result</a></code>
            </td>
        </tr></table>

### Sync {#DatagramSocket.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#DatagramSocket.Sync_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync2 {#DatagramSocket.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#DatagramSocket.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#DatagramSocket.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_Sync2_Result'>Node_Sync2_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#DatagramSocket.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#DatagramSocket.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#DatagramSocket.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_UpdateAttributes_Result'>Node_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>

## Provider {#Provider}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1042)*

<p>Provider implements the POSIX sockets API.</p>
<p><em>Warning:</em> This protocol is not yet ready for direct use by clients.
Instead, clients should use the BSD sockets API to interact with sockets.
We plan to change this protocol substantially and clients that couple
directly to this protocol will make those changes more difficult.</p>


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
&lt;EMPTY&gt;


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

<p>Looks up an interface by its index and returns its name. Returns
<code>ZX_ERR_NOT_FOUND</code> if the specified index doesn't exist.</p>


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

<p>Looks up an interface by its name and returns its flags. Returns
<code>ZX_ERR_NOT_FOUND</code> if the specified name doesn't exist.</p>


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

<p>Looks up an interface by its name and returns its index. Returns
<code>ZX_ERR_NOT_FOUND</code> if the specified name doesn't exist.</p>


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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=709)*

<p>A stream socket.</p>
<p>This type's <a class='link' href='../fuchsia.io.Node/'>fuchsia.io.Node</a>/<a class='link' href='../fuchsia.io.Node/#Describe'>Describe</a> method returns a socket which is
used to transfer data to and from the caller. Signals are used to
communicate additional information about the state of the socket such as
connectedness and the presence of incoming connections in the case of a
listening socket.</p>
<p>All methods on this type are nonblocking; their exact behaviors match their
Linux counterparts.</p>
<p><em>Warning:</em> This protocol is not yet ready for direct use by clients.
Instead, clients should use the BSD sockets API to interact with sockets.
We plan to change this protocol substantially and clients that couple
directly to this protocol will make those changes more difficult.</p>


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
                <code><a class='link' href='#BaseNetworkSocket_AddIpMembership_Result'>BaseNetworkSocket_AddIpMembership_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_AddIpv6Membership_Result'>BaseNetworkSocket_AddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketAddIpMembership {#StreamSocket.BaseSocketAddIpMembership}

<p><b>DEPRECATED </b>- Use AddIpMembership instead</p>

#### Request {#StreamSocket.BaseSocketAddIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketAddIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketAddIpMembership_Result'>BaseNetworkSocket_BaseSocketAddIpMembership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketAddIpv6Membership {#StreamSocket.BaseSocketAddIpv6Membership}

<p><b>DEPRECATED </b>- Use AddIpv6Membership instead</p>

#### Request {#StreamSocket.BaseSocketAddIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketAddIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketAddIpv6Membership_Result'>BaseNetworkSocket_BaseSocketAddIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketBind {#StreamSocket.BaseSocketBind}

<p><b>DEPRECATED </b>- Use Bind instead</p>

#### Request {#StreamSocket.BaseSocketBind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketBind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketBind_Result'>BaseNetworkSocket_BaseSocketBind_Result</a></code>
            </td>
        </tr></table>

### BaseSocketConnect {#StreamSocket.BaseSocketConnect}

<p><b>DEPRECATED </b>- Use Connect instead</p>

#### Request {#StreamSocket.BaseSocketConnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketConnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketConnect_Result'>BaseNetworkSocket_BaseSocketConnect_Result</a></code>
            </td>
        </tr></table>

### BaseSocketDisconnect {#StreamSocket.BaseSocketDisconnect}

<p><b>DEPRECATED </b>- Use Disconnect instead</p>

#### Request {#StreamSocket.BaseSocketDisconnect_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketDisconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketDisconnect_Result'>BaseNetworkSocket_BaseSocketDisconnect_Result</a></code>
            </td>
        </tr></table>

### BaseSocketDropIpMembership {#StreamSocket.BaseSocketDropIpMembership}

<p><b>DEPRECATED </b>- Use DropIpMembership instead</p>

#### Request {#StreamSocket.BaseSocketDropIpMembership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#IpMulticastMembership'>IpMulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketDropIpMembership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketDropIpMembership_Result'>BaseNetworkSocket_BaseSocketDropIpMembership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketDropIpv6Membership {#StreamSocket.BaseSocketDropIpv6Membership}

<p><b>DEPRECATED </b>- Use DropIpv6Membership instead</p>

#### Request {#StreamSocket.BaseSocketDropIpv6Membership_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>membership</code></td>
            <td>
                <code><a class='link' href='#Ipv6MulticastMembership'>Ipv6MulticastMembership</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketDropIpv6Membership_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketDropIpv6Membership_Result'>BaseNetworkSocket_BaseSocketDropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpMulticastInterface {#StreamSocket.BaseSocketGetIpMulticastInterface}

<p><b>DEPRECATED </b>- Use GetIpMulticastInterface instead</p>

#### Request {#StreamSocket.BaseSocketGetIpMulticastInterface_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Result'>BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpMulticastLoopback {#StreamSocket.BaseSocketGetIpMulticastLoopback}

<p><b>DEPRECATED </b>- Use GetIpMulticastLoopback instead</p>

#### Request {#StreamSocket.BaseSocketGetIpMulticastLoopback_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Result'>BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpMulticastTtl {#StreamSocket.BaseSocketGetIpMulticastTtl}

<p><b>DEPRECATED </b>- Use GetIpMulticastTtl instead</p>

#### Request {#StreamSocket.BaseSocketGetIpMulticastTtl_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Result'>BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpPacketInfo {#StreamSocket.BaseSocketGetIpPacketInfo}

<p><b>DEPRECATED </b>- Use GetIpPacketInfo instead</p>

#### Request {#StreamSocket.BaseSocketGetIpPacketInfo_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpPacketInfo_Result'>BaseNetworkSocket_BaseSocketGetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpReceiveTypeOfService {#StreamSocket.BaseSocketGetIpReceiveTypeOfService}

<p><b>DEPRECATED </b>- Use GetIpReceiveTypeOfService instead</p>

#### Request {#StreamSocket.BaseSocketGetIpReceiveTypeOfService_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Result'>BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpTtl {#StreamSocket.BaseSocketGetIpTtl}

<p><b>DEPRECATED </b>- Use GetIpTtl instead</p>

#### Request {#StreamSocket.BaseSocketGetIpTtl_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpTtl_Result'>BaseNetworkSocket_BaseSocketGetIpTtl_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpTypeOfService {#StreamSocket.BaseSocketGetIpTypeOfService}

<p><b>DEPRECATED </b>- Use GetIpTypeOfService instead</p>

#### Request {#StreamSocket.BaseSocketGetIpTypeOfService_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpTypeOfService_Result'>BaseNetworkSocket_BaseSocketGetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6MulticastHops {#StreamSocket.BaseSocketGetIpv6MulticastHops}

<p><b>DEPRECATED </b>- Use GetIpv6MulticastHops instead</p>

#### Request {#StreamSocket.BaseSocketGetIpv6MulticastHops_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Result'>BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6MulticastInterface {#StreamSocket.BaseSocketGetIpv6MulticastInterface}

<p><b>DEPRECATED </b>- Use GetIpv6MulticastInterface instead</p>

#### Request {#StreamSocket.BaseSocketGetIpv6MulticastInterface_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Result'>BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6MulticastLoopback {#StreamSocket.BaseSocketGetIpv6MulticastLoopback}

<p><b>DEPRECATED </b>- Use GetIpv6MulticastLoopback instead</p>

#### Request {#StreamSocket.BaseSocketGetIpv6MulticastLoopback_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Result'>BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6Only {#StreamSocket.BaseSocketGetIpv6Only}

<p><b>DEPRECATED </b>- Use GetIpv6Only instead</p>

#### Request {#StreamSocket.BaseSocketGetIpv6Only_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6Only_Result'>BaseNetworkSocket_BaseSocketGetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6ReceiveTrafficClass {#StreamSocket.BaseSocketGetIpv6ReceiveTrafficClass}

<p><b>DEPRECATED </b>- Use GetIpv6ReceiveTrafficClass instead</p>

#### Request {#StreamSocket.BaseSocketGetIpv6ReceiveTrafficClass_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetIpv6TrafficClass {#StreamSocket.BaseSocketGetIpv6TrafficClass}

<p><b>DEPRECATED </b>- Use GetIpv6TrafficClass instead</p>

#### Request {#StreamSocket.BaseSocketGetIpv6TrafficClass_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Result'>BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetPeerName {#StreamSocket.BaseSocketGetPeerName}

<p><b>DEPRECATED </b>- Use GetPeerName instead</p>

#### Request {#StreamSocket.BaseSocketGetPeerName_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetPeerName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetPeerName_Result'>BaseNetworkSocket_BaseSocketGetPeerName_Result</a></code>
            </td>
        </tr></table>

### BaseSocketGetSockName {#StreamSocket.BaseSocketGetSockName}

<p><b>DEPRECATED </b>- Use GetSockName instead</p>

#### Request {#StreamSocket.BaseSocketGetSockName_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.BaseSocketGetSockName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetSockName_Result'>BaseNetworkSocket_BaseSocketGetSockName_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpMulticastInterface {#StreamSocket.BaseSocketSetIpMulticastInterface}

<p><b>DEPRECATED </b>- Use SetIpMulticastInterface instead</p>

#### Request {#StreamSocket.BaseSocketSetIpMulticastInterface_Request}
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


#### Response {#StreamSocket.BaseSocketSetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Result'>BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpMulticastLoopback {#StreamSocket.BaseSocketSetIpMulticastLoopback}

<p><b>DEPRECATED </b>- Use SetIpMulticastLoopback instead</p>

#### Request {#StreamSocket.BaseSocketSetIpMulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketSetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Result'>BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpMulticastTtl {#StreamSocket.BaseSocketSetIpMulticastTtl}

<p><b>DEPRECATED </b>- Use SetIpMulticastTtl instead</p>

#### Request {#StreamSocket.BaseSocketSetIpMulticastTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketSetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Result'>BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpPacketInfo {#StreamSocket.BaseSocketSetIpPacketInfo}

<p><b>DEPRECATED </b>- Use SetIpPacketInfo instead</p>

#### Request {#StreamSocket.BaseSocketSetIpPacketInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketSetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpPacketInfo_Result'>BaseNetworkSocket_BaseSocketSetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpReceiveTypeOfService {#StreamSocket.BaseSocketSetIpReceiveTypeOfService}

<p><b>DEPRECATED </b>- Use SetIpReceiveTypeOfService instead</p>

#### Request {#StreamSocket.BaseSocketSetIpReceiveTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketSetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Result'>BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpTtl {#StreamSocket.BaseSocketSetIpTtl}

<p><b>DEPRECATED </b>- Use SetIpTtl instead</p>

#### Request {#StreamSocket.BaseSocketSetIpTtl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketSetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpTtl_Result'>BaseNetworkSocket_BaseSocketSetIpTtl_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpTypeOfService {#StreamSocket.BaseSocketSetIpTypeOfService}

<p><b>DEPRECATED </b>- Use SetIpTypeOfService instead</p>

#### Request {#StreamSocket.BaseSocketSetIpTypeOfService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketSetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpTypeOfService_Result'>BaseNetworkSocket_BaseSocketSetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6MulticastHops {#StreamSocket.BaseSocketSetIpv6MulticastHops}

<p><b>DEPRECATED </b>- Use SetIpv6MulticastHops instead</p>

#### Request {#StreamSocket.BaseSocketSetIpv6MulticastHops_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketSetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Result'>BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6MulticastInterface {#StreamSocket.BaseSocketSetIpv6MulticastInterface}

<p><b>DEPRECATED </b>- Use SetIpv6MulticastInterface instead</p>

#### Request {#StreamSocket.BaseSocketSetIpv6MulticastInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketSetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Result'>BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6MulticastLoopback {#StreamSocket.BaseSocketSetIpv6MulticastLoopback}

<p><b>DEPRECATED </b>- Use SetIpv6MulticastLoopback instead</p>

#### Request {#StreamSocket.BaseSocketSetIpv6MulticastLoopback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketSetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Result'>BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6Only {#StreamSocket.BaseSocketSetIpv6Only}

<p><b>DEPRECATED </b>- Use SetIpv6Only instead</p>

#### Request {#StreamSocket.BaseSocketSetIpv6Only_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketSetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6Only_Result'>BaseNetworkSocket_BaseSocketSetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6ReceiveTrafficClass {#StreamSocket.BaseSocketSetIpv6ReceiveTrafficClass}

<p><b>DEPRECATED </b>- Use SetIpv6ReceiveTrafficClass instead</p>

#### Request {#StreamSocket.BaseSocketSetIpv6ReceiveTrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketSetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### BaseSocketSetIpv6TrafficClass {#StreamSocket.BaseSocketSetIpv6TrafficClass}

<p><b>DEPRECATED </b>- Use SetIpv6TrafficClass instead</p>

#### Request {#StreamSocket.BaseSocketSetIpv6TrafficClass_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#OptionalUint8'>OptionalUint8</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketSetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Result'>BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### BaseSocketShutdown {#StreamSocket.BaseSocketShutdown}

<p><b>DEPRECATED </b>- Use Shutdown instead</p>

#### Request {#StreamSocket.BaseSocketShutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketShutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketShutdown_Result'>BaseNetworkSocket_BaseSocketShutdown_Result</a></code>
            </td>
        </tr></table>

### BaseSocketShutdown2 {#StreamSocket.BaseSocketShutdown2}

<p><b>DEPRECATED </b>- Use Shutdown instead</p>

#### Request {#StreamSocket.BaseSocketShutdown2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ShutdownMode'>ShutdownMode</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.BaseSocketShutdown2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketShutdown2_Result'>BaseNetworkSocket_BaseSocketShutdown2_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_Bind_Result'>BaseNetworkSocket_Bind_Result</a></code>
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
&lt;EMPTY&gt;


#### Response {#StreamSocket.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Close2 {#StreamSocket.Close2}

<p>Terminates connection with object.</p>
<p>This method does not require any rights.</p>


#### Request {#StreamSocket.Close2_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.Close2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_Close2_Result'>Node_Close2_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_Connect_Result'>BaseNetworkSocket_Connect_Result</a></code>
            </td>
        </tr></table>

### Describe {#StreamSocket.Describe}

<p>Returns extra information about the type of the object.
If the <code>Describe</code> operation fails, the connection is closed.</p>
<p>This method does not require any rights.</p>


#### Request {#StreamSocket.Describe_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeInfo'>NodeInfo</a></code>
            </td>
        </tr></table>

### Describe2 {#StreamSocket.Describe2}

<p>Returns extra connection information and auxiliary handles.</p>
<ul>
<li><code>query</code> specifies the fields in <code>ConnectionInfo</code> that the caller is
interested in.</li>
</ul>
<ul>
<li><code>info</code> see <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionInfo'>ConnectionInfo</a> for details on the fields.</li>
</ul>
<p>When all known bits in <code>query</code> are set, the return value matches
the one from <a class='link' href='#OnConnectionInfo'>OnConnectionInfo</a>, as if the caller requested that event
using <a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>.</p>
<p>If the <code>Describe</code> operation fails, the connection is closed with the
associated error.</p>
<p>This method does not require any rights.</p>


#### Request {#StreamSocket.Describe2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfoQuery'>ConnectionInfoQuery</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.Describe2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfo'>ConnectionInfo</a></code>
            </td>
        </tr></table>

### Disconnect {#StreamSocket.Disconnect}

<p>Clears connection information from this socket.</p>


#### Request {#StreamSocket.Disconnect_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.Disconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_Disconnect_Result'>BaseNetworkSocket_Disconnect_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_DropIpMembership_Result'>BaseNetworkSocket_DropIpMembership_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_DropIpv6Membership_Result'>BaseNetworkSocket_DropIpv6Membership_Result</a></code>
            </td>
        </tr></table>

### GetAcceptConn {#StreamSocket.GetAcceptConn}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_ACCEPTCONN</code>.</p>


#### Request {#StreamSocket.GetAcceptConn_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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

### GetAttributes {#StreamSocket.GetAttributes}

<p>Acquires information about the node.</p>
<p>The attributes of a node should be stable, independent of the
specific protocol used to access it.</p>
<ul>
<li><code>query</code> a bit-mask specifying which attributes to fetch. The server
should not return more than necessary.</li>
</ul>
<ul>
<li><code>attributes</code> the returned attributes.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a> right.</p>


#### Request {#StreamSocket.GetAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>query</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributesQuery'>NodeAttributesQuery</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.GetAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_GetAttributes_Result'>Node_GetAttributes_Result</a></code>
            </td>
        </tr></table>

### GetBindToDevice {#StreamSocket.GetBindToDevice}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_BINDTODEVICE</code>.</p>


#### Request {#StreamSocket.GetBindToDevice_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpMulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpMulticastInterface_Result'>BaseNetworkSocket_GetIpMulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastLoopback {#StreamSocket.GetIpMulticastLoopback}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_LOOP</code>.</p>


#### Request {#StreamSocket.GetIpMulticastLoopback_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpMulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpMulticastLoopback_Result'>BaseNetworkSocket_GetIpMulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpMulticastTtl {#StreamSocket.GetIpMulticastTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_MULTICAST_TTL</code>.</p>


#### Request {#StreamSocket.GetIpMulticastTtl_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpMulticastTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpMulticastTtl_Result'>BaseNetworkSocket_GetIpMulticastTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpPacketInfo {#StreamSocket.GetIpPacketInfo}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_PKTINFO</code>.</p>


#### Request {#StreamSocket.GetIpPacketInfo_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpPacketInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpPacketInfo_Result'>BaseNetworkSocket_GetIpPacketInfo_Result</a></code>
            </td>
        </tr></table>

### GetIpReceiveTypeOfService {#StreamSocket.GetIpReceiveTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_RECVTOS</code>.</p>


#### Request {#StreamSocket.GetIpReceiveTypeOfService_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpReceiveTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpReceiveTypeOfService_Result'>BaseNetworkSocket_GetIpReceiveTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpTtl {#StreamSocket.GetIpTtl}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TTL</code>.</p>


#### Request {#StreamSocket.GetIpTtl_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpTtl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpTtl_Result'>BaseNetworkSocket_GetIpTtl_Result</a></code>
            </td>
        </tr></table>

### GetIpTypeOfService {#StreamSocket.GetIpTypeOfService}

<p>Get <code>SOL_IP</code> -&gt; <code>IP_TOS</code>.</p>


#### Request {#StreamSocket.GetIpTypeOfService_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpTypeOfService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpTypeOfService_Result'>BaseNetworkSocket_GetIpTypeOfService_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastHops {#StreamSocket.GetIpv6MulticastHops}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_HOPS</code>.</p>


#### Request {#StreamSocket.GetIpv6MulticastHops_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpv6MulticastHops_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6MulticastHops_Result'>BaseNetworkSocket_GetIpv6MulticastHops_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastInterface {#StreamSocket.GetIpv6MulticastInterface}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_IF</code>.</p>


#### Request {#StreamSocket.GetIpv6MulticastInterface_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpv6MulticastInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6MulticastInterface_Result'>BaseNetworkSocket_GetIpv6MulticastInterface_Result</a></code>
            </td>
        </tr></table>

### GetIpv6MulticastLoopback {#StreamSocket.GetIpv6MulticastLoopback}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_MULTICAST_LOOP</code>.</p>


#### Request {#StreamSocket.GetIpv6MulticastLoopback_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpv6MulticastLoopback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6MulticastLoopback_Result'>BaseNetworkSocket_GetIpv6MulticastLoopback_Result</a></code>
            </td>
        </tr></table>

### GetIpv6Only {#StreamSocket.GetIpv6Only}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_V6ONLY</code>.</p>


#### Request {#StreamSocket.GetIpv6Only_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpv6Only_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6Only_Result'>BaseNetworkSocket_GetIpv6Only_Result</a></code>
            </td>
        </tr></table>

### GetIpv6ReceiveTrafficClass {#StreamSocket.GetIpv6ReceiveTrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_RECVTCLASS</code>.</p>


#### Request {#StreamSocket.GetIpv6ReceiveTrafficClass_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpv6ReceiveTrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetIpv6TrafficClass {#StreamSocket.GetIpv6TrafficClass}

<p>Get <code>SOL_IPV6</code> -&gt; <code>IPV6_TCLASS</code>.</p>


#### Request {#StreamSocket.GetIpv6TrafficClass_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetIpv6TrafficClass_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6TrafficClass_Result'>BaseNetworkSocket_GetIpv6TrafficClass_Result</a></code>
            </td>
        </tr></table>

### GetKeepAlive {#StreamSocket.GetKeepAlive}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_KEEPALIVE</code>.</p>


#### Request {#StreamSocket.GetKeepAlive_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetPeerName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetPeerName_Result'>BaseNetworkSocket_GetPeerName_Result</a></code>
            </td>
        </tr></table>

### GetReceiveBuffer {#StreamSocket.GetReceiveBuffer}

<p>Get <code>SOL_SOCKET</code> -&gt; <code>SO_RCVBUF</code>.</p>


#### Request {#StreamSocket.GetReceiveBuffer_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetSockName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetSockName_Result'>BaseNetworkSocket_GetSockName_Result</a></code>
            </td>
        </tr></table>

### GetTcpCongestion {#StreamSocket.GetTcpCongestion}

<p>Get <code>SOL_TCP</code> -&gt; <code>TCP_CONGESTION</code>.</p>


#### Request {#StreamSocket.GetTcpCongestion_Request}
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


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
&lt;EMPTY&gt;


#### Response {#StreamSocket.GetTimestamp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetTimestamp_Result'>BaseSocket_GetTimestamp_Result</a></code>
            </td>
        </tr></table>

### IoToIo2Placeholder {#StreamSocket.IoToIo2Placeholder}

<p>This message should never be sent or received.</p>
<p>This declaration exists to let keep the Rust bindings compiling as we add and remove
transitional elements from the fuchsia.io protocols. Without this declaration, the
users of the Rust bindings fail to compile when there aren't any transitional protocol
elements.</p>
<p><b>DEPRECATED </b></p>

#### Request {#StreamSocket.IoToIo2Placeholder_Request}
&lt;EMPTY&gt;



### Listen {#StreamSocket.Listen}

<p>Begins listening for new incoming connections. At most <code>backlog</code>
connections will be buffered.</p>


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
&lt;EMPTY&gt;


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

### OnConnectionInfo {#StreamSocket.OnConnectionInfo}

<p>An event produced eagerly by the server if requested by
<a class='link' href='#ConnectionFlags.GET_CONNECTION_INFO'>ConnectionFlags.GET_CONNECTION_INFO</a>. This event will be the
first message from the server, and is sent exactly once.</p>
<ul>
<li><code>info</code> See <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionInfo'>ConnectionInfo</a> for details on the fields.
All members should be present.</li>
</ul>
<p>Different from <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OnOpen'>OnOpen</a>, an error during open/reopen is
always manifested as an epitaph.</p>




#### Response {#StreamSocket.OnConnectionInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionInfo'>ConnectionInfo</a></code>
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

### Reopen {#StreamSocket.Reopen}

<p>Creates another connection to the same node.</p>
<ul>
<li><code>options</code> options applicable to both <code>Open</code> and <code>Reopen</code>,
including negotiating protocol and restricting rights.
See <a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#ConnectionOptions'>ConnectionOptions</a>.</li>
<li><code>object_request</code> is the server end of a channel created for the new
connection. The caller may proceed to send messages on the
corresponding client end right away.</li>
</ul>
<p>For files, the cloned connection and the original connection have
independent seek offsets.</p>


#### Request {#StreamSocket.Reopen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ConnectionOptions'>ConnectionOptions</a></code>
            </td>
        </tr><tr>
            <td><code>object_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpMulticastInterface_Result'>BaseNetworkSocket_SetIpMulticastInterface_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpMulticastLoopback_Result'>BaseNetworkSocket_SetIpMulticastLoopback_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpMulticastTtl_Result'>BaseNetworkSocket_SetIpMulticastTtl_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpPacketInfo_Result'>BaseNetworkSocket_SetIpPacketInfo_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpReceiveTypeOfService_Result'>BaseNetworkSocket_SetIpReceiveTypeOfService_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpTtl_Result'>BaseNetworkSocket_SetIpTtl_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpTypeOfService_Result'>BaseNetworkSocket_SetIpTypeOfService_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6MulticastHops_Result'>BaseNetworkSocket_SetIpv6MulticastHops_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6MulticastInterface_Result'>BaseNetworkSocket_SetIpv6MulticastInterface_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6MulticastLoopback_Result'>BaseNetworkSocket_SetIpv6MulticastLoopback_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6Only_Result'>BaseNetworkSocket_SetIpv6Only_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result'>BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6TrafficClass_Result'>BaseNetworkSocket_SetIpv6TrafficClass_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_Shutdown_Result'>BaseNetworkSocket_Shutdown_Result</a></code>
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
                <code><a class='link' href='#BaseNetworkSocket_Shutdown2_Result'>BaseNetworkSocket_Shutdown2_Result</a></code>
            </td>
        </tr></table>

### Sync {#StreamSocket.Sync}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method does not require any rights.</p>


#### Request {#StreamSocket.Sync_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.Sync_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Sync2 {#StreamSocket.Sync2}

<p>Synchronizes updates to the node to the underlying media, if it exists.</p>
<p>This method will return when the filesystem server has flushed the
relevant updates to the underlying media, but does not guarantee the
underlying media has persisted the information, nor that any information
is committed to hardware. Clients may use <code>Sync</code> to ensure ordering
between operations.</p>
<p>This method does not require any rights.</p>


#### Request {#StreamSocket.Sync2_Request}
&lt;EMPTY&gt;


#### Response {#StreamSocket.Sync2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_Sync2_Result'>Node_Sync2_Result</a></code>
            </td>
        </tr></table>

### UpdateAttributes {#StreamSocket.UpdateAttributes}

<p>Updates information about the node.</p>
<ul>
<li><code>attributes</code> the presence of a table field in <code>attributes</code> indicates
the intent to update the corresponding attribute.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a> right.</p>


#### Request {#StreamSocket.UpdateAttributes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#NodeAttributes2'>NodeAttributes2</a></code>
            </td>
        </tr></table>


#### Response {#StreamSocket.UpdateAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node_UpdateAttributes_Result'>Node_UpdateAttributes_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BaseNetworkSocket_AddIpMembership_Response  {#BaseNetworkSocket_AddIpMembership_Response data-text="BaseNetworkSocket_AddIpMembership_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=248)*




&lt;EMPTY&gt;

### BaseNetworkSocket_AddIpv6Membership_Response  {#BaseNetworkSocket_AddIpv6Membership_Response data-text="BaseNetworkSocket_AddIpv6Membership_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=257)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketAddIpMembership_Response  {#BaseNetworkSocket_BaseSocketAddIpMembership_Response data-text="BaseNetworkSocket_BaseSocketAddIpMembership_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=456)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketAddIpv6Membership_Response  {#BaseNetworkSocket_BaseSocketAddIpv6Membership_Response data-text="BaseNetworkSocket_BaseSocketAddIpv6Membership_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=468)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketBind_Response  {#BaseNetworkSocket_BaseSocketBind_Response data-text="BaseNetworkSocket_BaseSocketBind_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=331)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketConnect_Response  {#BaseNetworkSocket_BaseSocketConnect_Response data-text="BaseNetworkSocket_BaseSocketConnect_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=337)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketDisconnect_Response  {#BaseNetworkSocket_BaseSocketDisconnect_Response data-text="BaseNetworkSocket_BaseSocketDisconnect_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=341)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketDropIpMembership_Response  {#BaseNetworkSocket_BaseSocketDropIpMembership_Response data-text="BaseNetworkSocket_BaseSocketDropIpMembership_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=462)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketDropIpv6Membership_Response  {#BaseNetworkSocket_BaseSocketDropIpv6Membership_Response data-text="BaseNetworkSocket_BaseSocketDropIpv6Membership_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=474)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Response  {#BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Response data-text="BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=424)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Response  {#BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Response data-text="BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=448)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Response  {#BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Response data-text="BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=436)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetIpPacketInfo_Response  {#BaseNetworkSocket_BaseSocketGetIpPacketInfo_Response data-text="BaseNetworkSocket_BaseSocketGetIpPacketInfo_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=399)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpPacketInfo_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Response  {#BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Response data-text="BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=411)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetIpTtl_Response  {#BaseNetworkSocket_BaseSocketGetIpTtl_Response data-text="BaseNetworkSocket_BaseSocketGetIpTtl_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=387)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpTtl_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetIpTypeOfService_Response  {#BaseNetworkSocket_BaseSocketGetIpTypeOfService_Response data-text="BaseNetworkSocket_BaseSocketGetIpTypeOfService_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=375)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpTypeOfService_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Response  {#BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Response data-text="BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=496)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Response  {#BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Response data-text="BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=484)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Response  {#BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Response data-text="BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=508)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetIpv6Only_Response  {#BaseNetworkSocket_BaseSocketGetIpv6Only_Response data-text="BaseNetworkSocket_BaseSocketGetIpv6Only_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=520)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6Only_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Response  {#BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Response data-text="BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=532)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Response  {#BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Response data-text="BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=544)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetPeerName_Response  {#BaseNetworkSocket_BaseSocketGetPeerName_Response data-text="BaseNetworkSocket_BaseSocketGetPeerName_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=351)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetPeerName_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketGetSockName_Response  {#BaseNetworkSocket_BaseSocketGetSockName_Response data-text="BaseNetworkSocket_BaseSocketGetSockName_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=345)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_BaseSocketGetSockName_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Response  {#BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Response data-text="BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=420)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Response  {#BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Response data-text="BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=444)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Response  {#BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Response data-text="BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=432)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketSetIpPacketInfo_Response  {#BaseNetworkSocket_BaseSocketSetIpPacketInfo_Response data-text="BaseNetworkSocket_BaseSocketSetIpPacketInfo_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=395)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Response  {#BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Response data-text="BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=407)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketSetIpTtl_Response  {#BaseNetworkSocket_BaseSocketSetIpTtl_Response data-text="BaseNetworkSocket_BaseSocketSetIpTtl_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=383)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketSetIpTypeOfService_Response  {#BaseNetworkSocket_BaseSocketSetIpTypeOfService_Response data-text="BaseNetworkSocket_BaseSocketSetIpTypeOfService_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=371)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Response  {#BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Response data-text="BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=492)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Response  {#BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Response data-text="BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=480)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Response  {#BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Response data-text="BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=504)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketSetIpv6Only_Response  {#BaseNetworkSocket_BaseSocketSetIpv6Only_Response data-text="BaseNetworkSocket_BaseSocketSetIpv6Only_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=516)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Response  {#BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Response data-text="BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=528)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Response  {#BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Response data-text="BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=540)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketShutdown2_Response  {#BaseNetworkSocket_BaseSocketShutdown2_Response data-text="BaseNetworkSocket_BaseSocketShutdown2_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=365)*




&lt;EMPTY&gt;

### BaseNetworkSocket_BaseSocketShutdown_Response  {#BaseNetworkSocket_BaseSocketShutdown_Response data-text="BaseNetworkSocket_BaseSocketShutdown_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=359)*




&lt;EMPTY&gt;

### BaseNetworkSocket_Bind_Response  {#BaseNetworkSocket_Bind_Response data-text="BaseNetworkSocket_Bind_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=152)*




&lt;EMPTY&gt;

### BaseNetworkSocket_Connect_Response  {#BaseNetworkSocket_Connect_Response data-text="BaseNetworkSocket_Connect_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=156)*




&lt;EMPTY&gt;

### BaseNetworkSocket_Disconnect_Response  {#BaseNetworkSocket_Disconnect_Response data-text="BaseNetworkSocket_Disconnect_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=158)*




&lt;EMPTY&gt;

### BaseNetworkSocket_DropIpMembership_Response  {#BaseNetworkSocket_DropIpMembership_Response data-text="BaseNetworkSocket_DropIpMembership_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=252)*




&lt;EMPTY&gt;

### BaseNetworkSocket_DropIpv6Membership_Response  {#BaseNetworkSocket_DropIpv6Membership_Response data-text="BaseNetworkSocket_DropIpv6Membership_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=261)*




&lt;EMPTY&gt;

### BaseNetworkSocket_GetIpMulticastInterface_Response  {#BaseNetworkSocket_GetIpMulticastInterface_Response data-text="BaseNetworkSocket_GetIpMulticastInterface_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=221)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpMulticastInterface_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetIpMulticastLoopback_Response  {#BaseNetworkSocket_GetIpMulticastLoopback_Response data-text="BaseNetworkSocket_GetIpMulticastLoopback_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=241)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpMulticastLoopback_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetIpMulticastTtl_Response  {#BaseNetworkSocket_GetIpMulticastTtl_Response data-text="BaseNetworkSocket_GetIpMulticastTtl_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=232)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpMulticastTtl_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetIpPacketInfo_Response  {#BaseNetworkSocket_GetIpPacketInfo_Response data-text="BaseNetworkSocket_GetIpPacketInfo_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=202)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpPacketInfo_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetIpReceiveTypeOfService_Response  {#BaseNetworkSocket_GetIpReceiveTypeOfService_Response data-text="BaseNetworkSocket_GetIpReceiveTypeOfService_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=211)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpReceiveTypeOfService_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetIpTtl_Response  {#BaseNetworkSocket_GetIpTtl_Response data-text="BaseNetworkSocket_GetIpTtl_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=193)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpTtl_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetIpTypeOfService_Response  {#BaseNetworkSocket_GetIpTypeOfService_Response data-text="BaseNetworkSocket_GetIpTypeOfService_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=182)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpTypeOfService_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetIpv6MulticastHops_Response  {#BaseNetworkSocket_GetIpv6MulticastHops_Response data-text="BaseNetworkSocket_GetIpv6MulticastHops_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=279)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpv6MulticastHops_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetIpv6MulticastInterface_Response  {#BaseNetworkSocket_GetIpv6MulticastInterface_Response data-text="BaseNetworkSocket_GetIpv6MulticastInterface_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=268)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpv6MulticastInterface_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetIpv6MulticastLoopback_Response  {#BaseNetworkSocket_GetIpv6MulticastLoopback_Response data-text="BaseNetworkSocket_GetIpv6MulticastLoopback_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=288)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpv6MulticastLoopback_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetIpv6Only_Response  {#BaseNetworkSocket_GetIpv6Only_Response data-text="BaseNetworkSocket_GetIpv6Only_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=297)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpv6Only_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Response  {#BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Response data-text="BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=308)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetIpv6TrafficClass_Response  {#BaseNetworkSocket_GetIpv6TrafficClass_Response data-text="BaseNetworkSocket_GetIpv6TrafficClass_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=321)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetIpv6TrafficClass_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetPeerName_Response  {#BaseNetworkSocket_GetPeerName_Response data-text="BaseNetworkSocket_GetPeerName_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=164)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetPeerName_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_GetSockName_Response  {#BaseNetworkSocket_GetSockName_Response data-text="BaseNetworkSocket_GetSockName_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=160)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseNetworkSocket_GetSockName_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseNetworkSocket_SetIpMulticastInterface_Response  {#BaseNetworkSocket_SetIpMulticastInterface_Response data-text="BaseNetworkSocket_SetIpMulticastInterface_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=219)*




&lt;EMPTY&gt;

### BaseNetworkSocket_SetIpMulticastLoopback_Response  {#BaseNetworkSocket_SetIpMulticastLoopback_Response data-text="BaseNetworkSocket_SetIpMulticastLoopback_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=239)*




&lt;EMPTY&gt;

### BaseNetworkSocket_SetIpMulticastTtl_Response  {#BaseNetworkSocket_SetIpMulticastTtl_Response data-text="BaseNetworkSocket_SetIpMulticastTtl_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=230)*




&lt;EMPTY&gt;

### BaseNetworkSocket_SetIpPacketInfo_Response  {#BaseNetworkSocket_SetIpPacketInfo_Response data-text="BaseNetworkSocket_SetIpPacketInfo_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=200)*




&lt;EMPTY&gt;

### BaseNetworkSocket_SetIpReceiveTypeOfService_Response  {#BaseNetworkSocket_SetIpReceiveTypeOfService_Response data-text="BaseNetworkSocket_SetIpReceiveTypeOfService_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=209)*




&lt;EMPTY&gt;

### BaseNetworkSocket_SetIpTtl_Response  {#BaseNetworkSocket_SetIpTtl_Response data-text="BaseNetworkSocket_SetIpTtl_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=191)*




&lt;EMPTY&gt;

### BaseNetworkSocket_SetIpTypeOfService_Response  {#BaseNetworkSocket_SetIpTypeOfService_Response data-text="BaseNetworkSocket_SetIpTypeOfService_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=180)*




&lt;EMPTY&gt;

### BaseNetworkSocket_SetIpv6MulticastHops_Response  {#BaseNetworkSocket_SetIpv6MulticastHops_Response data-text="BaseNetworkSocket_SetIpv6MulticastHops_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=277)*




&lt;EMPTY&gt;

### BaseNetworkSocket_SetIpv6MulticastInterface_Response  {#BaseNetworkSocket_SetIpv6MulticastInterface_Response data-text="BaseNetworkSocket_SetIpv6MulticastInterface_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=266)*




&lt;EMPTY&gt;

### BaseNetworkSocket_SetIpv6MulticastLoopback_Response  {#BaseNetworkSocket_SetIpv6MulticastLoopback_Response data-text="BaseNetworkSocket_SetIpv6MulticastLoopback_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=286)*




&lt;EMPTY&gt;

### BaseNetworkSocket_SetIpv6Only_Response  {#BaseNetworkSocket_SetIpv6Only_Response data-text="BaseNetworkSocket_SetIpv6Only_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=295)*




&lt;EMPTY&gt;

### BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Response  {#BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Response data-text="BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=306)*




&lt;EMPTY&gt;

### BaseNetworkSocket_SetIpv6TrafficClass_Response  {#BaseNetworkSocket_SetIpv6TrafficClass_Response data-text="BaseNetworkSocket_SetIpv6TrafficClass_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=319)*




&lt;EMPTY&gt;

### BaseNetworkSocket_Shutdown2_Response  {#BaseNetworkSocket_Shutdown2_Response data-text="BaseNetworkSocket_Shutdown2_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=175)*




&lt;EMPTY&gt;

### BaseNetworkSocket_Shutdown_Response  {#BaseNetworkSocket_Shutdown_Response data-text="BaseNetworkSocket_Shutdown_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=170)*




&lt;EMPTY&gt;

### BaseSocket_GetAcceptConn_Response  {#BaseSocket_GetAcceptConn_Response data-text="BaseSocket_GetAcceptConn_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=122)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetAcceptConn_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=131)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetBindToDevice_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=45)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetBroadcast_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=38)*




&lt;EMPTY&gt;

### BaseSocket_GetKeepAlive_Response  {#BaseSocket_GetKeepAlive_Response data-text="BaseSocket_GetKeepAlive_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=72)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetKeepAlive_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=100)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetLinger_Response.linger">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=90)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetNoCheck_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=81)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetOutOfBandInline_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetReceiveBuffer_Response  {#BaseSocket_GetReceiveBuffer_Response data-text="BaseSocket_GetReceiveBuffer_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=63)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetReceiveBuffer_Response.value_bytes">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=29)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetReuseAddress_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=110)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetReusePort_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=54)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetSendBuffer_Response.value_bytes">
            <td><code>value_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BaseSocket_GetTimestamp_Response  {#BaseSocket_GetTimestamp_Response data-text="BaseSocket_GetTimestamp_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=140)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BaseSocket_GetTimestamp_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=129)*




&lt;EMPTY&gt;

### BaseSocket_SetBroadcast_Response  {#BaseSocket_SetBroadcast_Response data-text="BaseSocket_SetBroadcast_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=43)*




&lt;EMPTY&gt;

### BaseSocket_SetKeepAlive_Response  {#BaseSocket_SetKeepAlive_Response data-text="BaseSocket_SetKeepAlive_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=70)*




&lt;EMPTY&gt;

### BaseSocket_SetLinger_Response  {#BaseSocket_SetLinger_Response data-text="BaseSocket_SetLinger_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=98)*




&lt;EMPTY&gt;

### BaseSocket_SetNoCheck_Response  {#BaseSocket_SetNoCheck_Response data-text="BaseSocket_SetNoCheck_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=88)*




&lt;EMPTY&gt;

### BaseSocket_SetOutOfBandInline_Response  {#BaseSocket_SetOutOfBandInline_Response data-text="BaseSocket_SetOutOfBandInline_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=79)*




&lt;EMPTY&gt;

### BaseSocket_SetReceiveBuffer_Response  {#BaseSocket_SetReceiveBuffer_Response data-text="BaseSocket_SetReceiveBuffer_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=61)*




&lt;EMPTY&gt;

### BaseSocket_SetReuseAddress_Response  {#BaseSocket_SetReuseAddress_Response data-text="BaseSocket_SetReuseAddress_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=27)*




&lt;EMPTY&gt;

### BaseSocket_SetReusePort_Response  {#BaseSocket_SetReusePort_Response data-text="BaseSocket_SetReusePort_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=108)*




&lt;EMPTY&gt;

### BaseSocket_SetSendBuffer_Response  {#BaseSocket_SetSendBuffer_Response data-text="BaseSocket_SetSendBuffer_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=52)*




&lt;EMPTY&gt;

### BaseSocket_SetTimestamp_Response  {#BaseSocket_SetTimestamp_Response data-text="BaseSocket_SetTimestamp_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=138)*




&lt;EMPTY&gt;

### DatagramSocket_GetInfo_Response  {#DatagramSocket_GetInfo_Response data-text="DatagramSocket_GetInfo_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=688)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocket_GetInfo_Response.domain">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=653)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocket_RecvMsg_Response.addr">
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
                <code><a class='link' href='#DatagramSocketRecvControlData'>DatagramSocketRecvControlData</a></code>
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=680)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocket_SendMsg_Response.len">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=581)*




&lt;EMPTY&gt;

### IpMulticastMembership  {#IpMulticastMembership data-text="IpMulticastMembership"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=550)*

<p>IPv4 multicast membership options.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="IpMulticastMembership.iface">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=560)*

<p>IPv6 multicast membership options.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ipv6MulticastMembership.iface">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1054)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_DatagramSocket_Response.s">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1062)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_InterfaceIndexToName_Response.name">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1076)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_InterfaceNameToFlags_Response.flags">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1069)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_InterfaceNameToIndex_Response.index">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1047)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Provider_StreamSocket_Response.s">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=720)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_Accept_Response.addr">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=726)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetInfo_Response.domain">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=840)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpCongestion_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=754)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpCork_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=808)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpDeferAccept_Response.value_secs">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=822)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpInfo_Response.info">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=781)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpKeepAliveCount_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=763)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpKeepAliveIdle_Response.value_secs">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=772)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpKeepAliveInterval_Response.value_secs">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=799)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpLinger_Response.value_secs">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=745)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpMaxSegment_Response.value_bytes">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=736)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpNoDelay_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=831)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpQuickAck_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=790)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpSynCount_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=849)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpUserTimeout_Response.value_millis">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=817)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamSocket_GetTcpWindowClamp_Response.value">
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
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=716)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpCongestion_Response  {#StreamSocket_SetTcpCongestion_Response data-text="StreamSocket_SetTcpCongestion_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=838)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpCork_Response  {#StreamSocket_SetTcpCork_Response data-text="StreamSocket_SetTcpCork_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=752)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpDeferAccept_Response  {#StreamSocket_SetTcpDeferAccept_Response data-text="StreamSocket_SetTcpDeferAccept_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=806)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpKeepAliveCount_Response  {#StreamSocket_SetTcpKeepAliveCount_Response data-text="StreamSocket_SetTcpKeepAliveCount_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=779)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpKeepAliveIdle_Response  {#StreamSocket_SetTcpKeepAliveIdle_Response data-text="StreamSocket_SetTcpKeepAliveIdle_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=761)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpKeepAliveInterval_Response  {#StreamSocket_SetTcpKeepAliveInterval_Response data-text="StreamSocket_SetTcpKeepAliveInterval_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=770)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpLinger_Response  {#StreamSocket_SetTcpLinger_Response data-text="StreamSocket_SetTcpLinger_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=797)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpMaxSegment_Response  {#StreamSocket_SetTcpMaxSegment_Response data-text="StreamSocket_SetTcpMaxSegment_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=743)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpNoDelay_Response  {#StreamSocket_SetTcpNoDelay_Response data-text="StreamSocket_SetTcpNoDelay_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=734)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpQuickAck_Response  {#StreamSocket_SetTcpQuickAck_Response data-text="StreamSocket_SetTcpQuickAck_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=829)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpSynCount_Response  {#StreamSocket_SetTcpSynCount_Response data-text="StreamSocket_SetTcpSynCount_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=788)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpUserTimeout_Response  {#StreamSocket_SetTcpUserTimeout_Response data-text="StreamSocket_SetTcpUserTimeout_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=847)*




&lt;EMPTY&gt;

### StreamSocket_SetTcpWindowClamp_Response  {#StreamSocket_SetTcpWindowClamp_Response data-text="StreamSocket_SetTcpWindowClamp_Response"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=815)*




&lt;EMPTY&gt;



## **ENUMS**

### DatagramSocketProtocol [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DatagramSocketProtocol}
Type: <code>uint32</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=984)*

<p>Protocols supported by <a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#DatagramSocket'>DatagramSocket</a>.</p>
<p><code>DatagramSocketProtocol</code> enumerates the protocols supported by the network
stack over datagram sockets.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DatagramSocketProtocol.UDP">
            <td><code>UDP</code></td>
            <td><code>1</code></td>
            <td><p>UDP (User Datagram Protocol).</p>
<p>A UDP socket is equivalent to the POSIX API of <code>SOCK_DGRAM</code> with a
protocol of 0 or <code>IPPROTO_UDP</code>.</p>

</td>
        </tr><tr id="DatagramSocketProtocol.ICMP_ECHO">
            <td><code>ICMP_ECHO</code></td>
            <td><code>2</code></td>
            <td><p>ICMP (Internet Control Message Protocol) echo.</p>
<p>An ICMP echo socket is equivalent to the POSIX API of <code>SOCK_DGRAM</code> with
a protocol of <code>IPPROTO_ICMP</code> <code>IPPROTO_ICMPV6</code> (depending on provided
domain).</p>
<p>Datagrams sent over an ICMP echo socket <em>must</em> have a valid ICMP or
ICMPv6 echo header.</p>

</td>
        </tr></table>

### Domain [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Domain}
Type: <code>int16</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=970)*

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

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1005)*

<p>Protocols supported by <a class='link' href='../fuchsia.posix.socket/'>fuchsia.posix.socket</a>/<a class='link' href='../fuchsia.posix.socket/#StreamSocket'>StreamSocket</a>.</p>
<p><code>StreamSocketProtocol</code> enumerates the protocols supported by the network
stack over stream sockets.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StreamSocketProtocol.TCP">
            <td><code>TCP</code></td>
            <td><code>0</code></td>
            <td><p>TCP (Transmission Control Protocol).</p>
<p>A TCP socket is equivalent to the POSIX API of <code>SOCK_STREAM</code> with a
protocol of 0 or <code>IPPROTO_TCP</code>.</p>

</td>
        </tr></table>

### TcpCongestionControl [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TcpCongestionControl}
Type: <code>uint32</code>

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=859)*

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

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=880)*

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

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=865)*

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

### DatagramSocketRecvControlData  {#DatagramSocketRecvControlData data-text="DatagramSocketRecvControlData"}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=656)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DatagramSocketRecvControlData.network">
            <td>1</td>
            <td><code>network</code></td>
            <td>
                <code><a class='link' href='#NetworkSocketRecvControlData'>NetworkSocketRecvControlData</a></code>
            </td>
            <td><p>Network socket ancillary data.</p>

</td>
        </tr></table>

### DatagramSocketSendControlData  {#DatagramSocketSendControlData data-text="DatagramSocketSendControlData"}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=675)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DatagramSocketSendControlData.network">
            <td>1</td>
            <td><code>network</code></td>
            <td>
                <code><a class='link' href='#NetworkSocketSendControlData'>NetworkSocketSendControlData</a></code>
            </td>
            <td><p>Network socket ancillary data.</p>

</td>
        </tr></table>

### InterfaceAddresses  {#InterfaceAddresses data-text="InterfaceAddresses"}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=949)*

<p>Holds information about an interface and its addresses.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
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

### NetworkSocketRecvControlData  {#NetworkSocketRecvControlData data-text="NetworkSocketRecvControlData"}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=598)*

<p>Network socket (L3) ancillary data that can be received.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="NetworkSocketRecvControlData.socket">
            <td>1</td>
            <td><code>socket</code></td>
            <td>
                <code><a class='link' href='#SocketRecvControlData'>SocketRecvControlData</a></code>
            </td>
            <td><p>Socket level ancillary data.</p>

</td>
        </tr></table>

### NetworkSocketSendControlData  {#NetworkSocketSendControlData data-text="NetworkSocketSendControlData"}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=595)*

<p>Network socket (L3) ancillary data that can be sent.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### SocketRecvControlData  {#SocketRecvControlData data-text="SocketRecvControlData"}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=586)*

<p>Socket level ancillary data that can be received.</p>
<p>These match the POSIX <code>SOL_SOCKET</code> options.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="SocketRecvControlData.timestamp_ns">
            <td>1</td>
            <td><code>timestamp_ns</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The time in nanoseconds since epoch (January 1 1970 GMT) at which a
packet was received.</p>
<p>Present if the <code>SOL_SOCKET</code> -&gt; <code>SO_TIMESTAMP</code> option is enabled.</p>

</td>
        </tr></table>

### TcpInfo  {#TcpInfo data-text="TcpInfo"}


*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=889)*

<p>TCP protocol state.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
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

### BaseNetworkSocket_AddIpMembership_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_AddIpMembership_Result data-text="BaseNetworkSocket_AddIpMembership_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=248)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_AddIpMembership_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_AddIpMembership_Response'>BaseNetworkSocket_AddIpMembership_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_AddIpMembership_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_AddIpv6Membership_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_AddIpv6Membership_Result data-text="BaseNetworkSocket_AddIpv6Membership_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=257)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_AddIpv6Membership_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_AddIpv6Membership_Response'>BaseNetworkSocket_AddIpv6Membership_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_AddIpv6Membership_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketAddIpMembership_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketAddIpMembership_Result data-text="BaseNetworkSocket_BaseSocketAddIpMembership_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=456)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketAddIpMembership_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketAddIpMembership_Response'>BaseNetworkSocket_BaseSocketAddIpMembership_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketAddIpMembership_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketAddIpv6Membership_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketAddIpv6Membership_Result data-text="BaseNetworkSocket_BaseSocketAddIpv6Membership_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=468)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketAddIpv6Membership_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketAddIpv6Membership_Response'>BaseNetworkSocket_BaseSocketAddIpv6Membership_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketAddIpv6Membership_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketBind_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketBind_Result data-text="BaseNetworkSocket_BaseSocketBind_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=331)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketBind_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketBind_Response'>BaseNetworkSocket_BaseSocketBind_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketBind_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketConnect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketConnect_Result data-text="BaseNetworkSocket_BaseSocketConnect_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=337)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketConnect_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketConnect_Response'>BaseNetworkSocket_BaseSocketConnect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketConnect_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketDisconnect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketDisconnect_Result data-text="BaseNetworkSocket_BaseSocketDisconnect_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=341)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketDisconnect_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketDisconnect_Response'>BaseNetworkSocket_BaseSocketDisconnect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketDisconnect_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketDropIpMembership_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketDropIpMembership_Result data-text="BaseNetworkSocket_BaseSocketDropIpMembership_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=462)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketDropIpMembership_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketDropIpMembership_Response'>BaseNetworkSocket_BaseSocketDropIpMembership_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketDropIpMembership_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketDropIpv6Membership_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketDropIpv6Membership_Result data-text="BaseNetworkSocket_BaseSocketDropIpv6Membership_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=474)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketDropIpv6Membership_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketDropIpv6Membership_Response'>BaseNetworkSocket_BaseSocketDropIpv6Membership_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketDropIpv6Membership_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Result data-text="BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=424)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Response'>BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpMulticastInterface_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Result data-text="BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=448)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Response'>BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpMulticastLoopback_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Result data-text="BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=436)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Response'>BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpMulticastTtl_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpPacketInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpPacketInfo_Result data-text="BaseNetworkSocket_BaseSocketGetIpPacketInfo_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=399)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpPacketInfo_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpPacketInfo_Response'>BaseNetworkSocket_BaseSocketGetIpPacketInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpPacketInfo_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Result data-text="BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=411)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Response'>BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpReceiveTypeOfService_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpTtl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpTtl_Result data-text="BaseNetworkSocket_BaseSocketGetIpTtl_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=387)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpTtl_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpTtl_Response'>BaseNetworkSocket_BaseSocketGetIpTtl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpTtl_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpTypeOfService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpTypeOfService_Result data-text="BaseNetworkSocket_BaseSocketGetIpTypeOfService_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=375)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpTypeOfService_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpTypeOfService_Response'>BaseNetworkSocket_BaseSocketGetIpTypeOfService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpTypeOfService_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Result data-text="BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=496)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Response'>BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6MulticastHops_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Result data-text="BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=484)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Response'>BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6MulticastInterface_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Result data-text="BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=508)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Response'>BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6MulticastLoopback_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpv6Only_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpv6Only_Result data-text="BaseNetworkSocket_BaseSocketGetIpv6Only_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=520)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6Only_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6Only_Response'>BaseNetworkSocket_BaseSocketGetIpv6Only_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6Only_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Result data-text="BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=532)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Response'>BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6ReceiveTrafficClass_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Result data-text="BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=544)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Response'>BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetIpv6TrafficClass_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetPeerName_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetPeerName_Result data-text="BaseNetworkSocket_BaseSocketGetPeerName_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=351)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetPeerName_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetPeerName_Response'>BaseNetworkSocket_BaseSocketGetPeerName_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetPeerName_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketGetSockName_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketGetSockName_Result data-text="BaseNetworkSocket_BaseSocketGetSockName_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=345)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketGetSockName_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketGetSockName_Response'>BaseNetworkSocket_BaseSocketGetSockName_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketGetSockName_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Result data-text="BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=420)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Response'>BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpMulticastInterface_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Result data-text="BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=444)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Response'>BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpMulticastLoopback_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Result data-text="BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=432)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Response'>BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpMulticastTtl_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpPacketInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpPacketInfo_Result data-text="BaseNetworkSocket_BaseSocketSetIpPacketInfo_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=395)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpPacketInfo_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpPacketInfo_Response'>BaseNetworkSocket_BaseSocketSetIpPacketInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpPacketInfo_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Result data-text="BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=407)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Response'>BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpReceiveTypeOfService_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpTtl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpTtl_Result data-text="BaseNetworkSocket_BaseSocketSetIpTtl_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=383)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpTtl_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpTtl_Response'>BaseNetworkSocket_BaseSocketSetIpTtl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpTtl_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpTypeOfService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpTypeOfService_Result data-text="BaseNetworkSocket_BaseSocketSetIpTypeOfService_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=371)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpTypeOfService_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpTypeOfService_Response'>BaseNetworkSocket_BaseSocketSetIpTypeOfService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpTypeOfService_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Result data-text="BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=492)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Response'>BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpv6MulticastHops_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Result data-text="BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=480)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Response'>BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpv6MulticastInterface_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Result data-text="BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=504)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Response'>BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpv6MulticastLoopback_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpv6Only_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpv6Only_Result data-text="BaseNetworkSocket_BaseSocketSetIpv6Only_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=516)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpv6Only_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6Only_Response'>BaseNetworkSocket_BaseSocketSetIpv6Only_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpv6Only_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Result data-text="BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=528)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Response'>BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpv6ReceiveTrafficClass_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Result data-text="BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=540)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Response'>BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketSetIpv6TrafficClass_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketShutdown2_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketShutdown2_Result data-text="BaseNetworkSocket_BaseSocketShutdown2_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=365)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketShutdown2_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketShutdown2_Response'>BaseNetworkSocket_BaseSocketShutdown2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketShutdown2_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_BaseSocketShutdown_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_BaseSocketShutdown_Result data-text="BaseNetworkSocket_BaseSocketShutdown_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=359)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_BaseSocketShutdown_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_BaseSocketShutdown_Response'>BaseNetworkSocket_BaseSocketShutdown_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_BaseSocketShutdown_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_Bind_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_Bind_Result data-text="BaseNetworkSocket_Bind_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=152)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_Bind_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_Bind_Response'>BaseNetworkSocket_Bind_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_Bind_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_Connect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_Connect_Result data-text="BaseNetworkSocket_Connect_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=156)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_Connect_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_Connect_Response'>BaseNetworkSocket_Connect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_Connect_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_Disconnect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_Disconnect_Result data-text="BaseNetworkSocket_Disconnect_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=158)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_Disconnect_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_Disconnect_Response'>BaseNetworkSocket_Disconnect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_Disconnect_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_DropIpMembership_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_DropIpMembership_Result data-text="BaseNetworkSocket_DropIpMembership_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=252)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_DropIpMembership_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_DropIpMembership_Response'>BaseNetworkSocket_DropIpMembership_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_DropIpMembership_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_DropIpv6Membership_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_DropIpv6Membership_Result data-text="BaseNetworkSocket_DropIpv6Membership_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=261)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_DropIpv6Membership_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_DropIpv6Membership_Response'>BaseNetworkSocket_DropIpv6Membership_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_DropIpv6Membership_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpMulticastInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpMulticastInterface_Result data-text="BaseNetworkSocket_GetIpMulticastInterface_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=221)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpMulticastInterface_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpMulticastInterface_Response'>BaseNetworkSocket_GetIpMulticastInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpMulticastInterface_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpMulticastLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpMulticastLoopback_Result data-text="BaseNetworkSocket_GetIpMulticastLoopback_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=241)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpMulticastLoopback_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpMulticastLoopback_Response'>BaseNetworkSocket_GetIpMulticastLoopback_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpMulticastLoopback_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpMulticastTtl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpMulticastTtl_Result data-text="BaseNetworkSocket_GetIpMulticastTtl_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=232)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpMulticastTtl_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpMulticastTtl_Response'>BaseNetworkSocket_GetIpMulticastTtl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpMulticastTtl_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpPacketInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpPacketInfo_Result data-text="BaseNetworkSocket_GetIpPacketInfo_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=202)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpPacketInfo_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpPacketInfo_Response'>BaseNetworkSocket_GetIpPacketInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpPacketInfo_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpReceiveTypeOfService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpReceiveTypeOfService_Result data-text="BaseNetworkSocket_GetIpReceiveTypeOfService_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=211)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpReceiveTypeOfService_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpReceiveTypeOfService_Response'>BaseNetworkSocket_GetIpReceiveTypeOfService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpReceiveTypeOfService_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpTtl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpTtl_Result data-text="BaseNetworkSocket_GetIpTtl_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=193)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpTtl_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpTtl_Response'>BaseNetworkSocket_GetIpTtl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpTtl_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpTypeOfService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpTypeOfService_Result data-text="BaseNetworkSocket_GetIpTypeOfService_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=182)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpTypeOfService_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpTypeOfService_Response'>BaseNetworkSocket_GetIpTypeOfService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpTypeOfService_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpv6MulticastHops_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpv6MulticastHops_Result data-text="BaseNetworkSocket_GetIpv6MulticastHops_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=279)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpv6MulticastHops_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6MulticastHops_Response'>BaseNetworkSocket_GetIpv6MulticastHops_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpv6MulticastHops_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpv6MulticastInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpv6MulticastInterface_Result data-text="BaseNetworkSocket_GetIpv6MulticastInterface_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=268)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpv6MulticastInterface_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6MulticastInterface_Response'>BaseNetworkSocket_GetIpv6MulticastInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpv6MulticastInterface_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpv6MulticastLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpv6MulticastLoopback_Result data-text="BaseNetworkSocket_GetIpv6MulticastLoopback_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=288)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpv6MulticastLoopback_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6MulticastLoopback_Response'>BaseNetworkSocket_GetIpv6MulticastLoopback_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpv6MulticastLoopback_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpv6Only_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpv6Only_Result data-text="BaseNetworkSocket_GetIpv6Only_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=297)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpv6Only_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6Only_Response'>BaseNetworkSocket_GetIpv6Only_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpv6Only_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result data-text="BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=308)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Response'>BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpv6ReceiveTrafficClass_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetIpv6TrafficClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetIpv6TrafficClass_Result data-text="BaseNetworkSocket_GetIpv6TrafficClass_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=321)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetIpv6TrafficClass_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetIpv6TrafficClass_Response'>BaseNetworkSocket_GetIpv6TrafficClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetIpv6TrafficClass_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetPeerName_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetPeerName_Result data-text="BaseNetworkSocket_GetPeerName_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=164)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetPeerName_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetPeerName_Response'>BaseNetworkSocket_GetPeerName_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetPeerName_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_GetSockName_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_GetSockName_Result data-text="BaseNetworkSocket_GetSockName_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=160)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_GetSockName_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_GetSockName_Response'>BaseNetworkSocket_GetSockName_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_GetSockName_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpMulticastInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpMulticastInterface_Result data-text="BaseNetworkSocket_SetIpMulticastInterface_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=219)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpMulticastInterface_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpMulticastInterface_Response'>BaseNetworkSocket_SetIpMulticastInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpMulticastInterface_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpMulticastLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpMulticastLoopback_Result data-text="BaseNetworkSocket_SetIpMulticastLoopback_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=239)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpMulticastLoopback_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpMulticastLoopback_Response'>BaseNetworkSocket_SetIpMulticastLoopback_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpMulticastLoopback_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpMulticastTtl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpMulticastTtl_Result data-text="BaseNetworkSocket_SetIpMulticastTtl_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=230)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpMulticastTtl_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpMulticastTtl_Response'>BaseNetworkSocket_SetIpMulticastTtl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpMulticastTtl_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpPacketInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpPacketInfo_Result data-text="BaseNetworkSocket_SetIpPacketInfo_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=200)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpPacketInfo_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpPacketInfo_Response'>BaseNetworkSocket_SetIpPacketInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpPacketInfo_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpReceiveTypeOfService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpReceiveTypeOfService_Result data-text="BaseNetworkSocket_SetIpReceiveTypeOfService_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=209)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpReceiveTypeOfService_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpReceiveTypeOfService_Response'>BaseNetworkSocket_SetIpReceiveTypeOfService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpReceiveTypeOfService_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpTtl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpTtl_Result data-text="BaseNetworkSocket_SetIpTtl_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=191)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpTtl_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpTtl_Response'>BaseNetworkSocket_SetIpTtl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpTtl_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpTypeOfService_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpTypeOfService_Result data-text="BaseNetworkSocket_SetIpTypeOfService_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=180)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpTypeOfService_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpTypeOfService_Response'>BaseNetworkSocket_SetIpTypeOfService_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpTypeOfService_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpv6MulticastHops_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpv6MulticastHops_Result data-text="BaseNetworkSocket_SetIpv6MulticastHops_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=277)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpv6MulticastHops_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6MulticastHops_Response'>BaseNetworkSocket_SetIpv6MulticastHops_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpv6MulticastHops_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpv6MulticastInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpv6MulticastInterface_Result data-text="BaseNetworkSocket_SetIpv6MulticastInterface_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=266)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpv6MulticastInterface_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6MulticastInterface_Response'>BaseNetworkSocket_SetIpv6MulticastInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpv6MulticastInterface_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpv6MulticastLoopback_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpv6MulticastLoopback_Result data-text="BaseNetworkSocket_SetIpv6MulticastLoopback_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=286)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpv6MulticastLoopback_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6MulticastLoopback_Response'>BaseNetworkSocket_SetIpv6MulticastLoopback_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpv6MulticastLoopback_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpv6Only_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpv6Only_Result data-text="BaseNetworkSocket_SetIpv6Only_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=295)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpv6Only_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6Only_Response'>BaseNetworkSocket_SetIpv6Only_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpv6Only_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result data-text="BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=306)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Response'>BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpv6ReceiveTrafficClass_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_SetIpv6TrafficClass_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_SetIpv6TrafficClass_Result data-text="BaseNetworkSocket_SetIpv6TrafficClass_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=319)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_SetIpv6TrafficClass_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_SetIpv6TrafficClass_Response'>BaseNetworkSocket_SetIpv6TrafficClass_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_SetIpv6TrafficClass_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_Shutdown2_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_Shutdown2_Result data-text="BaseNetworkSocket_Shutdown2_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=175)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_Shutdown2_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_Shutdown2_Response'>BaseNetworkSocket_Shutdown2_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_Shutdown2_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseNetworkSocket_Shutdown_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseNetworkSocket_Shutdown_Result data-text="BaseNetworkSocket_Shutdown_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=170)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseNetworkSocket_Shutdown_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseNetworkSocket_Shutdown_Response'>BaseNetworkSocket_Shutdown_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseNetworkSocket_Shutdown_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetAcceptConn_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetAcceptConn_Result data-text="BaseSocket_GetAcceptConn_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=122)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetAcceptConn_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetAcceptConn_Response'>BaseSocket_GetAcceptConn_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetAcceptConn_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetBindToDevice_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetBindToDevice_Result data-text="BaseSocket_GetBindToDevice_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=131)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetBindToDevice_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBindToDevice_Response'>BaseSocket_GetBindToDevice_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetBindToDevice_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetBroadcast_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetBroadcast_Result data-text="BaseSocket_GetBroadcast_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=45)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetBroadcast_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetBroadcast_Response'>BaseSocket_GetBroadcast_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetBroadcast_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetError_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetError_Result data-text="BaseSocket_GetError_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=38)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetError_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetError_Response'>BaseSocket_GetError_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetError_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetKeepAlive_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetKeepAlive_Result data-text="BaseSocket_GetKeepAlive_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=72)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetKeepAlive_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetKeepAlive_Response'>BaseSocket_GetKeepAlive_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetKeepAlive_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetLinger_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetLinger_Result data-text="BaseSocket_GetLinger_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=100)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetLinger_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetLinger_Response'>BaseSocket_GetLinger_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetLinger_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetNoCheck_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetNoCheck_Result data-text="BaseSocket_GetNoCheck_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=90)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetNoCheck_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetNoCheck_Response'>BaseSocket_GetNoCheck_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetNoCheck_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetOutOfBandInline_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetOutOfBandInline_Result data-text="BaseSocket_GetOutOfBandInline_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=81)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetOutOfBandInline_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetOutOfBandInline_Response'>BaseSocket_GetOutOfBandInline_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetOutOfBandInline_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetReceiveBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetReceiveBuffer_Result data-text="BaseSocket_GetReceiveBuffer_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=63)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetReceiveBuffer_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReceiveBuffer_Response'>BaseSocket_GetReceiveBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetReceiveBuffer_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetReuseAddress_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetReuseAddress_Result data-text="BaseSocket_GetReuseAddress_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=29)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetReuseAddress_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReuseAddress_Response'>BaseSocket_GetReuseAddress_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetReuseAddress_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetReusePort_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetReusePort_Result data-text="BaseSocket_GetReusePort_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=110)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetReusePort_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetReusePort_Response'>BaseSocket_GetReusePort_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetReusePort_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetSendBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetSendBuffer_Result data-text="BaseSocket_GetSendBuffer_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=54)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetSendBuffer_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetSendBuffer_Response'>BaseSocket_GetSendBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetSendBuffer_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_GetTimestamp_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_GetTimestamp_Result data-text="BaseSocket_GetTimestamp_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=140)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_GetTimestamp_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_GetTimestamp_Response'>BaseSocket_GetTimestamp_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_GetTimestamp_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetBindToDevice_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetBindToDevice_Result data-text="BaseSocket_SetBindToDevice_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=129)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetBindToDevice_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBindToDevice_Response'>BaseSocket_SetBindToDevice_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetBindToDevice_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetBroadcast_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetBroadcast_Result data-text="BaseSocket_SetBroadcast_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=43)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetBroadcast_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetBroadcast_Response'>BaseSocket_SetBroadcast_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetBroadcast_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetKeepAlive_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetKeepAlive_Result data-text="BaseSocket_SetKeepAlive_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=70)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetKeepAlive_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetKeepAlive_Response'>BaseSocket_SetKeepAlive_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetKeepAlive_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetLinger_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetLinger_Result data-text="BaseSocket_SetLinger_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=98)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetLinger_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetLinger_Response'>BaseSocket_SetLinger_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetLinger_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetNoCheck_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetNoCheck_Result data-text="BaseSocket_SetNoCheck_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=88)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetNoCheck_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetNoCheck_Response'>BaseSocket_SetNoCheck_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetNoCheck_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetOutOfBandInline_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetOutOfBandInline_Result data-text="BaseSocket_SetOutOfBandInline_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=79)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetOutOfBandInline_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetOutOfBandInline_Response'>BaseSocket_SetOutOfBandInline_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetOutOfBandInline_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetReceiveBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetReceiveBuffer_Result data-text="BaseSocket_SetReceiveBuffer_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=61)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetReceiveBuffer_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReceiveBuffer_Response'>BaseSocket_SetReceiveBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetReceiveBuffer_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetReuseAddress_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetReuseAddress_Result data-text="BaseSocket_SetReuseAddress_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=27)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetReuseAddress_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReuseAddress_Response'>BaseSocket_SetReuseAddress_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetReuseAddress_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetReusePort_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetReusePort_Result data-text="BaseSocket_SetReusePort_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=108)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetReusePort_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetReusePort_Response'>BaseSocket_SetReusePort_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetReusePort_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetSendBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetSendBuffer_Result data-text="BaseSocket_SetSendBuffer_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=52)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetSendBuffer_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetSendBuffer_Response'>BaseSocket_SetSendBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetSendBuffer_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BaseSocket_SetTimestamp_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BaseSocket_SetTimestamp_Result data-text="BaseSocket_SetTimestamp_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=138)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BaseSocket_SetTimestamp_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BaseSocket_SetTimestamp_Response'>BaseSocket_SetTimestamp_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BaseSocket_SetTimestamp_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DatagramSocket_GetInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DatagramSocket_GetInfo_Result data-text="DatagramSocket_GetInfo_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=688)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocket_GetInfo_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_GetInfo_Response'>DatagramSocket_GetInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DatagramSocket_GetInfo_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DatagramSocket_RecvMsg_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DatagramSocket_RecvMsg_Result data-text="DatagramSocket_RecvMsg_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=653)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocket_RecvMsg_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_RecvMsg_Response'>DatagramSocket_RecvMsg_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DatagramSocket_RecvMsg_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DatagramSocket_SendMsg_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DatagramSocket_SendMsg_Result data-text="DatagramSocket_SendMsg_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=680)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocket_SendMsg_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocket_SendMsg_Response'>DatagramSocket_SendMsg_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DatagramSocket_SendMsg_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### OptionalUint32 [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#OptionalUint32 data-text="OptionalUint32"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=576)*

<p>An optional uint32 value.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="OptionalUint32.value">
            <td>1</td>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="OptionalUint32.unset">
            <td>2</td>
            <td><code>unset</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td>
</td>
        </tr></table>

### OptionalUint8 [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#OptionalUint8 data-text="OptionalUint8"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=569)*

<p>An optional byte value.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="OptionalUint8.value">
            <td>1</td>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr><tr id="OptionalUint8.unset">
            <td>2</td>
            <td><code>unset</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Provider_DatagramSocket_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Provider_DatagramSocket_Result data-text="Provider_DatagramSocket_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1054)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Provider_DatagramSocket_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_DatagramSocket_Response'>Provider_DatagramSocket_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Provider_DatagramSocket_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Provider_InterfaceIndexToName_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Provider_InterfaceIndexToName_Result data-text="Provider_InterfaceIndexToName_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1062)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Provider_InterfaceIndexToName_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceIndexToName_Response'>Provider_InterfaceIndexToName_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Provider_InterfaceIndexToName_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Provider_InterfaceNameToFlags_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Provider_InterfaceNameToFlags_Result data-text="Provider_InterfaceNameToFlags_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1076)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Provider_InterfaceNameToFlags_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceNameToFlags_Response'>Provider_InterfaceNameToFlags_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Provider_InterfaceNameToFlags_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Provider_InterfaceNameToIndex_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Provider_InterfaceNameToIndex_Result data-text="Provider_InterfaceNameToIndex_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1069)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Provider_InterfaceNameToIndex_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_InterfaceNameToIndex_Response'>Provider_InterfaceNameToIndex_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Provider_InterfaceNameToIndex_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Provider_StreamSocket_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Provider_StreamSocket_Result data-text="Provider_StreamSocket_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1047)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Provider_StreamSocket_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provider_StreamSocket_Response'>Provider_StreamSocket_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Provider_StreamSocket_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_Accept_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StreamSocket_Accept_Result data-text="StreamSocket_Accept_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=720)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_Accept_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_Accept_Response'>StreamSocket_Accept_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_Accept_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetInfo_Result data-text="StreamSocket_GetInfo_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=726)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetInfo_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetInfo_Response'>StreamSocket_GetInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetInfo_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpCongestion_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpCongestion_Result data-text="StreamSocket_GetTcpCongestion_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=840)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpCongestion_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpCongestion_Response'>StreamSocket_GetTcpCongestion_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpCongestion_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpCork_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpCork_Result data-text="StreamSocket_GetTcpCork_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=754)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpCork_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpCork_Response'>StreamSocket_GetTcpCork_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpCork_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpDeferAccept_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpDeferAccept_Result data-text="StreamSocket_GetTcpDeferAccept_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=808)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpDeferAccept_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpDeferAccept_Response'>StreamSocket_GetTcpDeferAccept_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpDeferAccept_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpInfo_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpInfo_Result data-text="StreamSocket_GetTcpInfo_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=822)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpInfo_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpInfo_Response'>StreamSocket_GetTcpInfo_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpInfo_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpKeepAliveCount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpKeepAliveCount_Result data-text="StreamSocket_GetTcpKeepAliveCount_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=781)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpKeepAliveCount_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveCount_Response'>StreamSocket_GetTcpKeepAliveCount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpKeepAliveCount_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpKeepAliveIdle_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpKeepAliveIdle_Result data-text="StreamSocket_GetTcpKeepAliveIdle_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=763)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpKeepAliveIdle_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveIdle_Response'>StreamSocket_GetTcpKeepAliveIdle_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpKeepAliveIdle_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpKeepAliveInterval_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpKeepAliveInterval_Result data-text="StreamSocket_GetTcpKeepAliveInterval_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=772)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpKeepAliveInterval_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpKeepAliveInterval_Response'>StreamSocket_GetTcpKeepAliveInterval_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpKeepAliveInterval_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpLinger_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpLinger_Result data-text="StreamSocket_GetTcpLinger_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=799)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpLinger_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpLinger_Response'>StreamSocket_GetTcpLinger_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpLinger_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpMaxSegment_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpMaxSegment_Result data-text="StreamSocket_GetTcpMaxSegment_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=745)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpMaxSegment_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpMaxSegment_Response'>StreamSocket_GetTcpMaxSegment_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpMaxSegment_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpNoDelay_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpNoDelay_Result data-text="StreamSocket_GetTcpNoDelay_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=736)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpNoDelay_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpNoDelay_Response'>StreamSocket_GetTcpNoDelay_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpNoDelay_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpQuickAck_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpQuickAck_Result data-text="StreamSocket_GetTcpQuickAck_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=831)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpQuickAck_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpQuickAck_Response'>StreamSocket_GetTcpQuickAck_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpQuickAck_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpSynCount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpSynCount_Result data-text="StreamSocket_GetTcpSynCount_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=790)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpSynCount_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpSynCount_Response'>StreamSocket_GetTcpSynCount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpSynCount_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpUserTimeout_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpUserTimeout_Result data-text="StreamSocket_GetTcpUserTimeout_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=849)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpUserTimeout_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpUserTimeout_Response'>StreamSocket_GetTcpUserTimeout_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpUserTimeout_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_GetTcpWindowClamp_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_GetTcpWindowClamp_Result data-text="StreamSocket_GetTcpWindowClamp_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=817)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_GetTcpWindowClamp_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_GetTcpWindowClamp_Response'>StreamSocket_GetTcpWindowClamp_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_GetTcpWindowClamp_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_Listen_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_Listen_Result data-text="StreamSocket_Listen_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=716)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_Listen_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_Listen_Response'>StreamSocket_Listen_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_Listen_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpCongestion_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpCongestion_Result data-text="StreamSocket_SetTcpCongestion_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=838)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpCongestion_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpCongestion_Response'>StreamSocket_SetTcpCongestion_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpCongestion_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpCork_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpCork_Result data-text="StreamSocket_SetTcpCork_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=752)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpCork_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpCork_Response'>StreamSocket_SetTcpCork_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpCork_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpDeferAccept_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpDeferAccept_Result data-text="StreamSocket_SetTcpDeferAccept_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=806)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpDeferAccept_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpDeferAccept_Response'>StreamSocket_SetTcpDeferAccept_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpDeferAccept_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpKeepAliveCount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpKeepAliveCount_Result data-text="StreamSocket_SetTcpKeepAliveCount_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=779)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpKeepAliveCount_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveCount_Response'>StreamSocket_SetTcpKeepAliveCount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpKeepAliveCount_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpKeepAliveIdle_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpKeepAliveIdle_Result data-text="StreamSocket_SetTcpKeepAliveIdle_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=761)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpKeepAliveIdle_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveIdle_Response'>StreamSocket_SetTcpKeepAliveIdle_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpKeepAliveIdle_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpKeepAliveInterval_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpKeepAliveInterval_Result data-text="StreamSocket_SetTcpKeepAliveInterval_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=770)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpKeepAliveInterval_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpKeepAliveInterval_Response'>StreamSocket_SetTcpKeepAliveInterval_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpKeepAliveInterval_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpLinger_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpLinger_Result data-text="StreamSocket_SetTcpLinger_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=797)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpLinger_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpLinger_Response'>StreamSocket_SetTcpLinger_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpLinger_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpMaxSegment_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpMaxSegment_Result data-text="StreamSocket_SetTcpMaxSegment_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=743)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpMaxSegment_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpMaxSegment_Response'>StreamSocket_SetTcpMaxSegment_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpMaxSegment_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpNoDelay_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpNoDelay_Result data-text="StreamSocket_SetTcpNoDelay_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=734)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpNoDelay_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpNoDelay_Response'>StreamSocket_SetTcpNoDelay_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpNoDelay_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpQuickAck_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpQuickAck_Result data-text="StreamSocket_SetTcpQuickAck_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=829)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpQuickAck_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpQuickAck_Response'>StreamSocket_SetTcpQuickAck_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpQuickAck_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpSynCount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpSynCount_Result data-text="StreamSocket_SetTcpSynCount_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=788)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpSynCount_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpSynCount_Response'>StreamSocket_SetTcpSynCount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpSynCount_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpUserTimeout_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpUserTimeout_Result data-text="StreamSocket_SetTcpUserTimeout_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=847)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpUserTimeout_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpUserTimeout_Response'>StreamSocket_SetTcpUserTimeout_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpUserTimeout_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.posix/'>fuchsia.posix</a>/<a class='link' href='../fuchsia.posix/#Errno'>Errno</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StreamSocket_SetTcpWindowClamp_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StreamSocket_SetTcpWindowClamp_Result data-text="StreamSocket_SetTcpWindowClamp_Result"}
*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=815)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StreamSocket_SetTcpWindowClamp_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StreamSocket_SetTcpWindowClamp_Response'>StreamSocket_SetTcpWindowClamp_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StreamSocket_SetTcpWindowClamp_Result.err">
            <td>2</td>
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

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=1016)*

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

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=604)*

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

*Defined in [fuchsia.posix.socket/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix.socket/socket.fidl;l=612)*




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





