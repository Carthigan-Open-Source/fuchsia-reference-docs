[TOC]

# fuchsia.net.name


## **PROTOCOLS**

## DnsServerWatcher {#DnsServerWatcher}
*Defined in [fuchsia.net.name/server_watcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.name/server_watcher.fidl;l=8)*

<p>Provides a hanging get interface to watch for DNS servers configuration.</p>

### WatchServers {#fuchsia.net.name/DnsServerWatcher.WatchServers}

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
                <code>vector&lt;<a class='link' href='#DnsServer'>DnsServer</a>&gt;</code>
            </td>
        </tr></table>

## LookupAdmin {#LookupAdmin}
*Defined in [fuchsia.net.name/lookup_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.name/lookup_admin.fidl;l=12)*

<p>Provides administration controls over name resolution settings.</p>

### GetDnsServers {#fuchsia.net.name/LookupAdmin.GetDnsServers}

<p>Gets the DNS servers currently in use to resolve name lookups.</p>
<ul>
<li>response <code>servers</code> The list of servers in use by <code>LookupAdmin</code>, in priority order.</li>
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
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a>&gt;</code>
            </td>
        </tr></table>

### SetDnsServers {#fuchsia.net.name/LookupAdmin.SetDnsServers}

<p>Sets the DNS servers to <code>servers</code></p>
<ul>
<li>request <code>servers</code> The list of servers to use for domain name resolution, in priority
order. An empty list means no servers will be used and name resolution may fail. Each
<code>SocketAddress</code> in <code>servers</code> must be a valid unicast socket address. The list of servers
will be deduplicated.</li>
</ul>
<ul>
<li>error Returns <code>ZX_ERR_INVALID_ARGS</code> if any of the provided addresses does not meet the
conditions above.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>servers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#LookupAdmin_SetDnsServers_Result'>LookupAdmin_SetDnsServers_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### LookupAdmin_SetDnsServers_Response {#LookupAdmin_SetDnsServers_Response}
*Defined in [fuchsia.net.name/lookup_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.name/lookup_admin.fidl;l=21)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>





## **TABLES**

### DhcpDnsServerSource {#DhcpDnsServerSource}


*Defined in [fuchsia.net.name/dns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.name/dns.fidl;l=14)*

<p>Extra information about DNS servers discovered through DHCPv4.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DhcpDnsServerSource.source_interface">
            <td>1</td>
            <td><code>source_interface</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The interface index over which this server was discovered.</p>
</td>
        </tr></table>

### Dhcpv6DnsServerSource {#Dhcpv6DnsServerSource}


*Defined in [fuchsia.net.name/dns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.name/dns.fidl;l=26)*

<p>Extra information about DNS servers discovered through DHCPv6.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Dhcpv6DnsServerSource.source_interface">
            <td>1</td>
            <td><code>source_interface</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The interface index over which this server was discovered.</p>
</td>
        </tr></table>

### DnsServer {#DnsServer}


*Defined in [fuchsia.net.name/dns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.name/dns.fidl;l=45)*

<p>A DNS server configuration.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DnsServer.address">
            <td>1</td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
            <td><p>The server's address, must be provided.</p>
</td>
        </tr><tr id="DnsServer.source">
            <td>2</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#DnsServerSource'>DnsServerSource</a></code>
            </td>
            <td><p>The configuration source for this server. Defaults to
<a class='link' href='#DnsServerSource.static_source'>DnsServerSource.static_source</a>.</p>
</td>
        </tr></table>

### NdpDnsServerSource {#NdpDnsServerSource}


*Defined in [fuchsia.net.name/dns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.name/dns.fidl;l=20)*

<p>Extra information about DNS servers discovered through NDP.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="NdpDnsServerSource.source_interface">
            <td>1</td>
            <td><code>source_interface</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The interface index over which this server was discovered.</p>
</td>
        </tr></table>

### StaticDnsServerSource {#StaticDnsServerSource}


*Defined in [fuchsia.net.name/dns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.name/dns.fidl;l=10)*

<p>Extra information about statically set DNS servers.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>



## **UNIONS**

### DnsServerSource {#DnsServerSource}
*Defined in [fuchsia.net.name/dns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.name/dns.fidl;l=32)*

<p>The configuration source for a <a class='link' href='#DnsServer'>DnsServer</a>.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DnsServerSource.static_source">
            <td><code>static_source</code></td>
            <td>
                <code><a class='link' href='#StaticDnsServerSource'>StaticDnsServerSource</a></code>
            </td>
            <td><p>The server is statically configured through
<a class='link' href='#LookupAdmin.SetDefaultServers'>LookupAdmin.SetDefaultServers</a>.</p>
</td>
        </tr><tr id="DnsServerSource.dhcp">
            <td><code>dhcp</code></td>
            <td>
                <code><a class='link' href='#DhcpDnsServerSource'>DhcpDnsServerSource</a></code>
            </td>
            <td><p>The server was discovered through DHCPv4.</p>
</td>
        </tr><tr id="DnsServerSource.ndp">
            <td><code>ndp</code></td>
            <td>
                <code><a class='link' href='#NdpDnsServerSource'>NdpDnsServerSource</a></code>
            </td>
            <td><p>The server was discovered through an NDP Router Advertisement.</p>
</td>
        </tr><tr id="DnsServerSource.dhcpv6">
            <td><code>dhcpv6</code></td>
            <td>
                <code><a class='link' href='#Dhcpv6DnsServerSource'>Dhcpv6DnsServerSource</a></code>
            </td>
            <td><p>The server was discovered through DHCPv6.</p>
</td>
        </tr></table>

### LookupAdmin_SetDnsServers_Result {#LookupAdmin_SetDnsServers_Result}
*Defined in [fuchsia.net.name/lookup_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.name/lookup_admin.fidl;l=21)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LookupAdmin_SetDnsServers_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LookupAdmin_SetDnsServers_Response'>LookupAdmin_SetDnsServers_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="LookupAdmin_SetDnsServers_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







