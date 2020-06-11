[TOC]

# fuchsia.net.dhcpv6


## **PROTOCOLS**

## ClientProvider {#ClientProvider}
*Defined in [fuchsia.net.dhcpv6/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.dhcpv6/client.fidl#39)*

<p>Provides a method to create new clients.</p>

### NewClient {#NewClient}

<p>Provides a DHCPv6 client.</p>
<ul>
<li>request <code>interface_id</code> the id of the interface the client will run on.</li>
<li>request <code>models</code> the <code>OperationalModels</code> the client will start in.
Empty or unsupported <code>models</code> will cause client creation to fail.</li>
<li>request <code>request</code> the channel handle that can be used to control the
newly created client. Will be closed if a client cannot be created,
with an epitaph explaining the reason.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>models</code></td>
            <td>
                <code><a class='link' href='#OperationalModels'>OperationalModels</a></code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Client'>Client</a>&gt;</code>
            </td>
        </tr></table>



## Client {#Client}
*Defined in [fuchsia.net.dhcpv6/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.dhcpv6/client.fidl#52)*

<p>Provides methods to watch for discovered network configurations.</p>

### WatchServers {#WatchServers}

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



## **STRUCTS**



## **ENUMS**

### RequestableOptionCode {#RequestableOptionCode}
Type: <code>uint32</code>

*Defined in [fuchsia.net.dhcpv6/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.dhcpv6/client.fidl#14)*

<p>Supported DHCPv6 option codes that can be included in the client's
<a href="https://tools.ietf.org/html/rfc8415#section-21.7">Option Request Option</a>.</p>
<p>See the full list of option codes
<a href="https://www.iana.org/assignments/dhcpv6-parameters/dhcpv6-parameters.xhtml#dhcpv6-parameters-2">here</a>.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>DNS_SERVERS</code></td>
            <td><code>23</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### Stateless {#Stateless}


*Defined in [fuchsia.net.dhcpv6/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.dhcpv6/client.fidl#21)*

<p>A DHCPv6 operational model where the client only sends information
requests and handles corresponding replies, as defined in
<a href="https://tools.ietf.org/html/rfc8415#section-6.1">RFC 8415, Section 6.1</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>options_to_request</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RequestableOptionCode'>RequestableOptionCode</a>&gt;[1]</code>
            </td>
            <td><p>A list of option codes to include in
<a href="https://tools.ietf.org/html/rfc8415#section-21.7">Option Request Option</a>.</p>
</td>
        </tr></table>

### OperationalModels {#OperationalModels}


*Defined in [fuchsia.net.dhcpv6/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.dhcpv6/client.fidl#33)*

<p>Operational models for a client.</p>
<p>The client will run all the provided models in parallel.</p>
<p>See the full list of operational models in
<a href="https://tools.ietf.org/html/rfc8415#section-6">RFC 8415, Section 6</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>stateless</code></td>
            <td>
                <code><a class='link' href='#Stateless'>Stateless</a></code>
            </td>
            <td></td>
        </tr></table>









