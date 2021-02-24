[TOC]

# fuchsia.net.dhcpv6


## **PROTOCOLS**

## Client {#Client}
*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=87)*

<p>Provides methods to watch for discovered network configurations.</p>

### WatchServers {#fuchsia.net.dhcpv6/Client.WatchServers}

<p>Returns a list of DNS servers.</p>
<p>First call always returns a snapshot of the current list of servers or blocks if an empty
list would be returned. Subsequent calls will block until the list of servers changes.</p>
<p>The list of servers changes over time by configuration or network topology changes,
expiration, etc. Callers must repeatedly call <code>WatchServers</code> and replace any previously
returned <code>servers</code> with new ones to avoid using stale or expired entries.</p>
<p>It is invalid to call <code>WatchServers</code> while a previous call is still pending. Doing so will
cause the <code>DnsServerWatcher</code> channel to be closed.</p>
<ul>
<li>response <code>servers</code> The list of servers to use for DNS resolution, in priority order.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>servers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net.name/'>fuchsia.net.name</a>/<a class='link' href='../fuchsia.net.name/#DnsServer'>DnsServer</a>&gt;</code>
            </td>
        </tr></table>

## ClientProvider {#ClientProvider}
*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=76)*

<p>Provides a method to create new clients.</p>

### NewClient {#fuchsia.net.dhcpv6/ClientProvider.NewClient}

<p>Provides a DHCPv6 client.</p>
<ul>
<li>request <code>params</code> the parameters to create the client with.</li>
<li>request <code>request</code> the channel handle that can be used to control the
newly created client. Will be closed if a client cannot be created,
with an epitaph explaining the reason.</li>
</ul>

#### Request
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



## **ENUMS**

### RequestableOptionCode {#RequestableOptionCode}
Type: <code>uint32</code>

*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=19)*

<p>Supported DHCPv6 option codes that can be included in the client's
<a href="https://tools.ietf.org/html/rfc8415#section-21.7">Option Request Option</a>.</p>
<p>See the full list of option codes
<a href="https://www.iana.org/assignments/dhcpv6-parameters/dhcpv6-parameters.xhtml#dhcpv6-parameters-2">here</a>.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RequestableOptionCode.DNS_SERVERS">
            <td><code>DNS_SERVERS</code></td>
            <td><code>23</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### NewClientParams {#NewClientParams}


*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=43)*

<p>Parameters for calling <a class='link' href='#ClientProvider.NewClient'>ClientProvider.NewClient</a>.</p>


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
        </tr><tr id="NewClientParams.models">
            <td>3</td>
            <td><code>models</code></td>
            <td>
                <code><a class='link' href='#OperationalModels'>OperationalModels</a></code>
            </td>
            <td><p>The <a class='link' href='#OperationalModels'>OperationalModels</a> the client will start in.</p>
<p>Client creation will fail if <code>models</code> is empty or unsupported.</p>
<p>Required.</p>
</td>
        </tr></table>

### OperationalModels {#OperationalModels}


*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=38)*

<p>Operational models for a client.</p>
<p>The client will run all the provided models in parallel.</p>
<p>See the full list of operational models in
<a href="https://tools.ietf.org/html/rfc8415#section-6">RFC 8415, Section 6</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="OperationalModels.stateless">
            <td>1</td>
            <td><code>stateless</code></td>
            <td>
                <code><a class='link' href='#Stateless'>Stateless</a></code>
            </td>
            <td></td>
        </tr></table>

### Stateless {#Stateless}


*Defined in [fuchsia.net.dhcpv6/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=26)*

<p>A DHCPv6 operational model where the client only sends information
requests and handles corresponding replies, as defined in
<a href="https://tools.ietf.org/html/rfc8415#section-6.1">RFC 8415, Section 6.1</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Stateless.options_to_request">
            <td>1</td>
            <td><code>options_to_request</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RequestableOptionCode'>RequestableOptionCode</a>&gt;[1]</code>
            </td>
            <td><p>A list of option codes to include in
<a href="https://tools.ietf.org/html/rfc8415#section-21.7">Option Request Option</a>.</p>
</td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="DEFAULT_CLIENT_PORT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.dhcpv6/client.fidl;l=12">DEFAULT_CLIENT_PORT</a></td>
            <td>
                    <code>546</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Default port a DHCPv6 client should listen to according to <a href="https://tools.ietf.org/html/rfc8415#section-7.2">RFC 8415,
Section 7.2</a>.</p>
</td>
        </tr>
    <tr id="RELAY_AGENT_AND_SERVER_LINK_LOCAL_MULTICAST_ADDRESS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.dhcpv6/server.fidl;l=11">RELAY_AGENT_AND_SERVER_LINK_LOCAL_MULTICAST_ADDRESS</a></td>
            <td><code>ff02::1:2</code></td>
                    <td><code>String</code></td>
            <td><p>The link-local multicast address used by a client to communicate with
neighboring (i.e. on-link) DHCPv6 relay agents and servers, as per
<a href="https://tools.ietf.org/html/rfc8415#section-7.1">RFC 8415, section 7.1</a>.
All servers and relay agents are members of this multicast group.</p>
</td>
        </tr>
    <tr id="RELAY_AGENT_AND_SERVER_PORT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.dhcpv6/server.fidl;l=15">RELAY_AGENT_AND_SERVER_PORT</a></td>
            <td>
                    <code>547</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The port a DHCPv6 server or relay agent listens to according to <a href="https://tools.ietf.org/html/rfc8415#section-7.2">RFC 8415,
Section 7.2</a>.</p>
</td>
        </tr>
    
</table>



