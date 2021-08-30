<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.net.dhcpv6



## **PROTOCOLS**

## Client {#Client}
*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=144)*

<p>Provides methods to watch for discovered network configurations.</p>
<p>This protocol encodes the underlying object's lifetime in both directions;
the underlying object is alive iff both ends of the protocol are open. That
is:</p>
<ul>
<li>Closing the client end causes the object to be destroyed.</li>
<li>Observing a closure of the server end indicates the object no longer
exists.</li>
</ul>


### Shutdown {#Client.Shutdown}

<p>Gracefully tears down the underlying object.</p>
<p>Blocks until any held addresses are gracefully released, as described
in
<a href="https://tools.ietf.org/html/rfc8415#section-18.2.7">RFC 8415, Section 18.2.7</a>.</p>
<p>The server end of the protocol is closed after this method returns.</p>
<ul>
<li>error a <code>zx.status</code> if any of the addresses were not gracefully
released, e.g. the client times out waiting for Reply to Release,
or the interface is down and sending Release fails.</li>
</ul>


#### Request {#Client.Shutdown_Request}
&lt;EMPTY&gt;


#### Response {#Client.Shutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Client_Shutdown_Result'>Client_Shutdown_Result</a></code>
            </td>
        </tr></table>

### WatchAddress {#Client.WatchAddress}

<p>Returns an address and its parameters.</p>
<p>Yields a value for every address acquired by the client.</p>
<p><a class='link' href='../fuchsia.net.interfaces.admin/'>fuchsia.net.interfaces.admin</a>/<a class='link' href='../fuchsia.net.interfaces.admin/#AddressParameters.address_state_provider'>AddressParameters.address_state_provider</a>
is closed if the address becomes invalid (its valid lifetime expires
and Renew and Rebind fail).</p>
<p>It is invalid to call this method while a previous call is pending.
Doing so will cause the server end of the protocol to be closed.</p>
<ul>
<li>response <code>address</code> the assigned address.</li>
<li>response <code>address_parameters</code> the parameters of the address.</li>
</ul>


#### Request {#Client.WatchAddress_Request}
&lt;EMPTY&gt;


#### Response {#Client.WatchAddress_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a></code>
            </td>
        </tr><tr>
            <td><code>address_parameters</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces.admin/'>fuchsia.net.interfaces.admin</a>/<a class='link' href='../fuchsia.net.interfaces.admin/#AddressParameters'>AddressParameters</a></code>
            </td>
        </tr></table>

### WatchServers {#Client.WatchServers}

<p>Returns a list of DNS servers.</p>
<p>First call always returns a snapshot of the current list of servers or blocks if an empty
list would be returned. Subsequent calls will block until the list of servers changes.</p>
<p>The list of servers changes over time by configuration or network topology changes,
expiration, etc. Callers must repeatedly call <code>WatchServers</code> and replace any previously
returned <code>servers</code> with new ones to avoid using stale or expired entries.</p>
<p>It is invalid to call this method while a previous call is pending. Doing so will cause the
server end of the protocol to be closed.</p>
<ul>
<li>response <code>servers</code> The list of servers to use for DNS resolution, in priority order.</li>
</ul>


#### Request {#Client.WatchServers_Request}
&lt;EMPTY&gt;


#### Response {#Client.WatchServers_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>servers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net.name/'>fuchsia.net.name</a>/<a class='link' href='../fuchsia.net.name/#DnsServer'>DnsServer</a>&gt;</code>
            </td>
        </tr></table>

## ClientProvider {#ClientProvider}
*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=123)*

<p>Provides a method to create new clients.</p>


### NewClient {#ClientProvider.NewClient}

<p>Provides a DHCPv6 client.</p>
<ul>
<li>request <code>params</code> the parameters to create the client with.</li>
<li>request <code>request</code> grants control over the client. Closed with an
epitaph if the client cannot be created.</li>
</ul>


#### Request {#ClientProvider.NewClient_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#NewClientParams'>NewClientParams</a></code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Client'>Client</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### Client_Shutdown_Response  {#Client_Shutdown_Response data-text="Client_Shutdown_Response"}
*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=176)*




&lt;EMPTY&gt;





## **TABLES**

### AddressAssignmentConfig  {#AddressAssignmentConfig data-text="AddressAssignmentConfig"}


*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=39)*

<p>Configuration for negotiating addresses.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="AddressAssignmentConfig.non_temporary_address_config">
            <td>1</td>
            <td><code>non_temporary_address_config</code></td>
            <td>
                <code><a class='link' href='#AddressConfig'>AddressConfig</a></code>
            </td>
            <td><p>Non-temporary address configuration.</p>
<p>Configures the client to negotiate non-temporary addresses (IA_NA), as
defined in
<a href="https://tools.ietf.org/html/rfc8415#section-6.2">RFC 8415, section 6.2</a>.</p>
<p>It not set, interpreted as an empty <code>AddressConfig</code> (no non-temporary
addresses will be negotiated).</p>

</td>
        </tr></table>

### AddressConfig  {#AddressConfig data-text="AddressConfig"}


*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=16)*

<p>Configuration for an address type.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="AddressConfig.address_count">
            <td>1</td>
            <td><code>address_count</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Number of addresses.</p>
<p>If not set, interpreted as 0 (no addresses will be requested).</p>

</td>
        </tr><tr id="AddressConfig.preferred_addresses">
            <td>2</td>
            <td><code>preferred_addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6Address'>Ipv6Address</a>&gt;</code>
            </td>
            <td><p>Preferred addresses.</p>
<p>Used for requesting specific addresses from DHCPv6 servers. The
addresses are used as hints by DHCPv6 servers, but may be ignored. If
the DHCPv6 server does not assign the preferred addresses and responds
with different addresses instead, the DHCPv6 client's behaviour is to
accept the assigned addresses.</p>
<p>The size of <code>preferred_addresses</code> must be less than or equal to
<code>address_count</code>, otherwise the <code>AddressConfig</code> is invalid.</p>
<p>Optional field. If not set, or if <code>preferred_addresses</code> is empty, no
address hints are provided.</p>

</td>
        </tr></table>

### ClientConfig  {#ClientConfig data-text="ClientConfig"}


*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=71)*

<p>Configuration for starting the DHCPv6 client.</p>
<p>If the configuration requests both addresses and other configuration
parameters, all information is requested in the same message exchange,
running in stateful mode. If only configuration parameters are requested
(no addresses), the client runs in stateless mode, as described in
<a href="https://tools.ietf.org/html/rfc8415#section-6.1">RFC 8415, Section 6.1</a>.</p>
<p>If the configuration does not request any information (neither addresses
nor other configuration information), the <a class='link' href='../fuchsia.net.dhcpv6/'>fuchsia.net.dhcpv6</a>/<a class='link' href='../fuchsia.net.dhcpv6/#Client'>Client</a>
creation will fail.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ClientConfig.address_assignment_config">
            <td>1</td>
            <td><code>address_assignment_config</code></td>
            <td>
                <code><a class='link' href='#AddressAssignmentConfig'>AddressAssignmentConfig</a></code>
            </td>
            <td><p>Configuration for negotiating addresses.</p>
<p>If set, the client runs in stateful mode, as described in
<a href="https://tools.ietf.org/html/rfc8415#section-6.2">RFC 8415, Section 6.2</a>.</p>
<p>If not set, interpreted as an empty <code>AddressAssignmentConfig</code> (no
addresses will be negotiated).</p>

</td>
        </tr><tr id="ClientConfig.information_config">
            <td>2</td>
            <td><code>information_config</code></td>
            <td>
                <code><a class='link' href='#InformationConfig'>InformationConfig</a></code>
            </td>
            <td><p>Configuration for requesting configuration information.</p>
<p>If not set, interpreted as an empty <code>InformationConfig</code> (no
configuration information will be requested).</p>

</td>
        </tr></table>

### InformationConfig  {#InformationConfig data-text="InformationConfig"}


*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=52)*

<p>Configuration for requesting configuration information.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="InformationConfig.dns_servers">
            <td>1</td>
            <td><code>dns_servers</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Request a list of available DNS servers
<a href="https://tools.ietf.org/html/rfc3646">RFC 3646</a>.</p>
<p>If not set, interpreted as false;</p>

</td>
        </tr></table>

### NewClientParams  {#NewClientParams data-text="NewClientParams"}


*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=89)*

<p>Parameters for calling <a class='link' href='../fuchsia.net.dhcpv6/'>fuchsia.net.dhcpv6</a>/<a class='link' href='../fuchsia.net.dhcpv6/#ClientProvider.NewClient'>ClientProvider.NewClient</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="NewClientParams.interface_id">
            <td>1</td>
            <td><code>interface_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The ID of the interface the client will run on.</p>
<p>Required.</p>

</td>
        </tr><tr id="NewClientParams.address">
            <td>2</td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6SocketAddress'>Ipv6SocketAddress</a></code>
            </td>
            <td><p>The socket address to use when communicating with servers.</p>
<p>DHCPv6 servers listen for link-local multicasts, so not using a
link-local address here may cause interoperability issues.</p>
<p>Client creation will fail with <code>INVALID_ARGS</code> if:</p>
<ul>
<li>a multicast address is provided;</li>
<li>or a link-local address is provided, and its zone index doesn't match
<code>interface_id</code> (Fuchsia has a 1:1 mapping from zone index to interface
ID).</li>
</ul>
<p>Client creation will fail if it fails to bind a socket to this address.</p>
<p>Required.</p>

</td>
        </tr><tr id="NewClientParams.config">
            <td>3</td>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#ClientConfig'>ClientConfig</a></code>
            </td>
            <td><p>The <a class='link' href='../fuchsia.net.dhcpv6/'>fuchsia.net.dhcpv6</a>/<a class='link' href='../fuchsia.net.dhcpv6/#ClientConfig'>ClientConfig</a> the client starts with.</p>
<p>Client creation will fail if <code>config</code> is not requesting any
information, or if it contains invalid fields.</p>
<p>Required.</p>

</td>
        </tr></table>



## **UNIONS**

### Client_Shutdown_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Client_Shutdown_Result data-text="Client_Shutdown_Result"}
*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=176)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Client_Shutdown_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Client_Shutdown_Response'>Client_Shutdown_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Client_Shutdown_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="DEFAULT_CLIENT_PORT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=13">DEFAULT_CLIENT_PORT</a></td>
            <td>
                    <code>546</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Default port a DHCPv6 client should listen to according to <a href="https://tools.ietf.org/html/rfc8415#section-7.2">RFC 8415,
Section 7.2</a>.</p>

</td>
        </tr>
    <tr id="RELAY_AGENT_AND_SERVER_LINK_LOCAL_MULTICAST_ADDRESS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcpv6/server.fidl;l=10">RELAY_AGENT_AND_SERVER_LINK_LOCAL_MULTICAST_ADDRESS</a></td>
            <td><code>ff02::1:2</code></td>
                    <td><code>String</code></td>
            <td><p>The link-local multicast address used by a client to communicate with
neighboring (i.e. on-link) DHCPv6 relay agents and servers, as per
<a href="https://tools.ietf.org/html/rfc8415#section-7.1">RFC 8415, section 7.1</a>.
All servers and relay agents are members of this multicast group.</p>

</td>
        </tr>
    <tr id="RELAY_AGENT_AND_SERVER_PORT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcpv6/server.fidl;l=14">RELAY_AGENT_AND_SERVER_PORT</a></td>
            <td>
                    <code>547</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The port a DHCPv6 server or relay agent listens to according to <a href="https://tools.ietf.org/html/rfc8415#section-7.2">RFC 8415,
Section 7.2</a>.</p>

</td>
        </tr>
    
</table>



