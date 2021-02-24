[TOC]

# fuchsia.net


## **PROTOCOLS**

## NameLookup {#NameLookup}
*Defined in [fuchsia.net/namelookup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=79)*


### LookupHostname {#fuchsia.net/NameLookup.LookupHostname}

<p>Look up a hostname by IP address.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#IpAddress'>IpAddress</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#NameLookup_LookupHostname_Result'>NameLookup_LookupHostname_Result</a></code>
            </td>
        </tr></table>

### LookupIp {#fuchsia.net/NameLookup.LookupIp}

<p>Look up a list of IP addresses by hostname.</p>
<p>If <code>hostname</code> is an Internationalized Domain Name, it must be encoded as per RFC 3490.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hostname</code></td>
            <td>
                <code><a class='link' href='#Hostname'>Hostname</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LookupIpOptions'>LookupIpOptions</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#NameLookup_LookupIp_Result'>NameLookup_LookupIp_Result</a></code>
            </td>
        </tr></table>

### LookupIp2 {#fuchsia.net/NameLookup.LookupIp2}

<p>Lookup a list of IP addresses by hostname.</p>
<p>If <code>hostname</code> is an Internationalized Domain Name, it must be encoded as per RFC 3490.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hostname</code></td>
            <td>
                <code><a class='link' href='#Hostname'>Hostname</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LookupIpOptions2'>LookupIpOptions2</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#NameLookup_LookupIp2_Result'>NameLookup_LookupIp2_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### IpAddressInfo {#IpAddressInfo}
*Defined in [fuchsia.net/namelookup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="IpAddressInfo.ipv4_addrs">
            <td><code>ipv4_addrs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Ipv4Address'>Ipv4Address</a>&gt;[256]</code>
            </td>
            <td><p>All of the IPv4 addresses for the requested hostname.</p>
</td>
            <td>No default</td>
        </tr><tr id="IpAddressInfo.ipv6_addrs">
            <td><code>ipv6_addrs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Ipv6Address'>Ipv6Address</a>&gt;[256]</code>
            </td>
            <td><p>All of the IPv6 addresses for the requested hostname.</p>
</td>
            <td>No default</td>
        </tr><tr id="IpAddressInfo.canonical_name">
            <td><code>canonical_name</code></td>
            <td>
                <code>string[256]?</code>
            </td>
            <td><p>The canonical name of the requested hostname (usually the DNS CNAME record, if one exists).</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Ipv4Address {#Ipv4Address}
*Defined in [fuchsia.net/net.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/net.fidl;l=18)*

<p>Ipv4Address is expressed in network byte order, so the most significant byte
(&quot;127&quot; in the address &quot;127.0.0.1&quot;) will be at index 0.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ipv4Address.addr">
            <td><code>addr</code></td>
            <td>
                <code>uint8[4]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Ipv4SocketAddress {#Ipv4SocketAddress}
*Defined in [fuchsia.net/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/socket.fidl;l=12)*

<p>An IPv4 socket address, composed of an IPv4 address and a port.</p>
<p>Inspired by the address definition in the <a href="https://pubs.opengroup.org/onlinepubs/9699919799/">POSIX specification</a>.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ipv4SocketAddress.address">
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td><p>IPv4 Address.</p>
</td>
            <td>No default</td>
        </tr><tr id="Ipv4SocketAddress.port">
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Transport-layer port.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Ipv6Address {#Ipv6Address}
*Defined in [fuchsia.net/net.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/net.fidl;l=24)*

<p>Ipv6Address is expressed in network byte order, so the most significant byte
(&quot;ff&quot; in the address &quot;ff02::1&quot;) will be at index 0.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ipv6Address.addr">
            <td><code>addr</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Ipv6SocketAddress {#Ipv6SocketAddress}
*Defined in [fuchsia.net/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/socket.fidl;l=24)*

<p>An IPV6 socket address, composed of an IPv6 address, a port, and a scope identifier.</p>
<p>Inspired by the address definition in the <a href="https://pubs.opengroup.org/onlinepubs/9699919799/">POSIX specification</a>.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ipv6SocketAddress.address">
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='#Ipv6Address'>Ipv6Address</a></code>
            </td>
            <td><p>IPv6 Address.</p>
</td>
            <td>No default</td>
        </tr><tr id="Ipv6SocketAddress.port">
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Transport-layer port.</p>
</td>
            <td>No default</td>
        </tr><tr id="Ipv6SocketAddress.zone_index">
            <td><code>zone_index</code></td>
            <td>
                <code><a class='link' href='#interface_id'>interface_id</a></code>
            </td>
            <td><p>Provides a means to identify to which zone a non-global address belongs.</p>
<p>A node may have interfaces attached to different zones of the same scope, for example
different link-local zones are disambiguated by the use of a <code>zone_index</code> providing the
interface identifier.</p>
<p><code>zone_index</code> 0 is the default zone.</p>
<p>See <a href="https://tools.ietf.org/html/rfc4007">RFC 4007</a> for terminology and examples.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### MacAddress {#MacAddress}
*Defined in [fuchsia.net/net.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/net.fidl;l=49)*

<p>A MAC address used to identify a network interface on the data link layer within the network.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MacAddress.octets">
            <td><code>octets</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NameLookup_LookupHostname_Response {#NameLookup_LookupHostname_Response}
*Defined in [fuchsia.net/namelookup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=90)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NameLookup_LookupHostname_Response.hostname">
            <td><code>hostname</code></td>
            <td>
                <code><a class='link' href='#Hostname'>Hostname</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NameLookup_LookupIp2_Response {#NameLookup_LookupIp2_Response}
*Defined in [fuchsia.net/namelookup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=88)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NameLookup_LookupIp2_Response.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#LookupResult'>LookupResult</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NameLookup_LookupIp_Response {#NameLookup_LookupIp_Response}
*Defined in [fuchsia.net/namelookup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=84)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NameLookup_LookupIp_Response.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#IpAddressInfo'>IpAddressInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Subnet {#Subnet}
*Defined in [fuchsia.net/net.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/net.fidl;l=37)*

<p>An IP address with its subnet prefix length.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Subnet.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>The Ipv4 or Ipv6 address.</p>
</td>
            <td>No default</td>
        </tr><tr id="Subnet.prefix_len">
            <td><code>prefix_len</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The prefix length of the netmask. E.g. for 192.168.1.0/24, the prefix
length is 24, corresponding to a netmask of 255.255.255.0.
For Ipv4, prefix_len must be in the range [0, 32].
For Ipv6, prefix_len must be in the range [0, 128].</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### IpVersion {#IpVersion}
Type: <code>uint32</code>

*Defined in [fuchsia.net/net.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/net.fidl;l=11)*

<p>IpVersion is an IP version.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="IpVersion.V4">
            <td><code>V4</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="IpVersion.V6">
            <td><code>V6</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### LookupError {#LookupError}
Type: <code>uint32</code>

*Defined in [fuchsia.net/namelookup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=19)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LookupError.NOT_FOUND">
            <td><code>NOT_FOUND</code></td>
            <td><code>1</code></td>
            <td><p>No result was found for this query.</p>
</td>
        </tr><tr id="LookupError.TRANSIENT">
            <td><code>TRANSIENT</code></td>
            <td><code>2</code></td>
            <td><p>The lookup failed, but may succeed at a later time. For instance, the
network or DNS server may be unreachable.</p>
</td>
        </tr><tr id="LookupError.INVALID_ARGS">
            <td><code>INVALID_ARGS</code></td>
            <td><code>3</code></td>
            <td><p>The lookup failed due to an invalid argument (for instance, the hostname was not encoded
correctly, or was too long).</p>
</td>
        </tr><tr id="LookupError.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>4</code></td>
            <td><p>The lookup failed due to an internal error.</p>
</td>
        </tr></table>



## **TABLES**

### LookupIpOptions2 {#LookupIpOptions2}


*Defined in [fuchsia.net/namelookup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=42)*

<p>Lookup operation options.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="LookupIpOptions2.ipv4_lookup">
            <td>1</td>
            <td><code>ipv4_lookup</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Include IPv4 results. Defaults to false.</p>
</td>
        </tr><tr id="LookupIpOptions2.ipv6_lookup">
            <td>2</td>
            <td><code>ipv6_lookup</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Include IPv6 results. Defaults to false.</p>
</td>
        </tr><tr id="LookupIpOptions2.sort_addresses">
            <td>3</td>
            <td><code>sort_addresses</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Sort addresses in order of preference.</p>
<p>It true, Addresses are sorted according to destination address selection described in <a href="https://tools.ietf.org/html/rfc6724#section-6">RFC
6724 Section 6</a>.</p>
<p>Defaults to false.</p>
</td>
        </tr></table>

### LookupResult {#LookupResult}


*Defined in [fuchsia.net/namelookup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=57)*

<p>The result of a lookup operation.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="LookupResult.addresses">
            <td>1</td>
            <td><code>addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#IpAddress'>IpAddress</a>&gt;[256]</code>
            </td>
            <td><p>The IP addresses resulting from a lookup.</p>
<p>If sorting was requested, <code>addresses</code> is sorted in order of preference, most preferred
destination address first.</p>
</td>
        </tr></table>



## **UNIONS**

### IpAddress {#IpAddress}
*Defined in [fuchsia.net/net.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/net.fidl;l=29)*

<p>Represents an IP address that may be either v4 or v6.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="IpAddress.ipv4">
            <td><code>ipv4</code></td>
            <td>
                <code><a class='link' href='#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td></td>
        </tr><tr id="IpAddress.ipv6">
            <td><code>ipv6</code></td>
            <td>
                <code><a class='link' href='#Ipv6Address'>Ipv6Address</a></code>
            </td>
            <td></td>
        </tr></table>

### NameLookup_LookupHostname_Result {#NameLookup_LookupHostname_Result}
*Defined in [fuchsia.net/namelookup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=90)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="NameLookup_LookupHostname_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NameLookup_LookupHostname_Response'>NameLookup_LookupHostname_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="NameLookup_LookupHostname_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LookupError'>LookupError</a></code>
            </td>
            <td></td>
        </tr></table>

### NameLookup_LookupIp2_Result {#NameLookup_LookupIp2_Result}
*Defined in [fuchsia.net/namelookup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=88)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="NameLookup_LookupIp2_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NameLookup_LookupIp2_Response'>NameLookup_LookupIp2_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="NameLookup_LookupIp2_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LookupError'>LookupError</a></code>
            </td>
            <td></td>
        </tr></table>

### NameLookup_LookupIp_Result {#NameLookup_LookupIp_Result}
*Defined in [fuchsia.net/namelookup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=84)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="NameLookup_LookupIp_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NameLookup_LookupIp_Response'>NameLookup_LookupIp_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="NameLookup_LookupIp_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LookupError'>LookupError</a></code>
            </td>
            <td></td>
        </tr></table>

### SocketAddress {#SocketAddress}
*Defined in [fuchsia.net/socket.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/socket.fidl;l=44)*

<p>Represents an IP socket address that may be either v4 or v6.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SocketAddress.ipv4">
            <td><code>ipv4</code></td>
            <td>
                <code><a class='link' href='#Ipv4SocketAddress'>Ipv4SocketAddress</a></code>
            </td>
            <td></td>
        </tr><tr id="SocketAddress.ipv6">
            <td><code>ipv6</code></td>
            <td>
                <code><a class='link' href='#Ipv6SocketAddress'>Ipv6SocketAddress</a></code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### LookupIpOptions {#LookupIpOptions}
Type: <code>uint8</code>

*Defined in [fuchsia.net/namelookup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=32)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LookupIpOptions.V4_ADDRS">
            <td>V4_ADDRS</td>
            <td>1</td>
            <td><p>If the lookup should return IPv4 addresses.</p>
</td>
        </tr><tr id="LookupIpOptions.V6_ADDRS">
            <td>V6_ADDRS</td>
            <td>2</td>
            <td><p>If the lookup should return IPv6 addresses.</p>
</td>
        </tr><tr id="LookupIpOptions.CNAME_LOOKUP">
            <td>CNAME_LOOKUP</td>
            <td>4</td>
            <td><p>If the lookup should return a canonical_name, if one exists.</p>
</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_HOSTNAME_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=66">MAX_HOSTNAME_SIZE</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum length of a hostname, as per <a href="https://tools.ietf.org/html/rfc1035#section-2.3.4">RFC 1035 section 2.3.4</a>.</p>
</td>
        </tr>
    <tr id="MAX_LOOKUP_IPS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=8">MAX_LOOKUP_IPS</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of IPs returned by a lookup.</p>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Hostname">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/namelookup.fidl;l=75">Hostname</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_HOSTNAME_SIZE'>MAX_HOSTNAME_SIZE</a></code>]</td>
            <td><p>A hostname.</p>
<p>Although the maximum length of a domain or hostname is 255 characters,
each label within a name must not be longer than 63 characters as per
<a href="https://tools.ietf.org/html/rfc1035#section-2.3.4">RFC 1035 section 2.3.4</a>.
A label in a host name is the alphanumeric characters or hyphens, seperated
by a period (e.g. abc.com has two labels, 'abc' and 'com').</p>
</td>
        </tr><tr id="interface_id">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net/net.fidl;l=8">interface_id</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>A unique non-zero interface identifier.</p>
</td>
        </tr></table>

