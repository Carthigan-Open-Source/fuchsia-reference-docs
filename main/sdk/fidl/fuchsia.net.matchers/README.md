<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.net.matchers

<p>A collection of fundamental matchers for network objects.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



## **STRUCTS**

### Address  {#Address data-text="Address"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=37)*
<p>A matcher for IP addresses.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Address.matcher">
            <td><code>matcher</code></td>
            <td>
                <code><a class='link' href='#AddressMatcherType'>AddressMatcherType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Address.invert">
            <td><code>invert</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether to check for an &quot;inverse&quot; or &quot;negative&quot; match (in which case,
if the matcher criteria do <em>not</em> apply, it <em>is</em> considered a match, and
vice versa).</p>
</td>
            <td>No default</td>
        </tr>
</table>

### AddressRange  {#AddressRange data-text="AddressRange"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=48)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="AddressRange.start">
            <td><code>start</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>The inclusive start of the address range.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AddressRange.end">
            <td><code>end</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>The inclusive end of the address range.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Between  {#Between data-text="Between"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=120)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Between.start">
            <td><code>start</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Start of the range, inclusive.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Between.end">
            <td><code>end</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>End of the range, inclusive.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Empty  {#Empty data-text="Empty"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=151)*
<p>An empty type for use in unions.</p>

&lt;EMPTY&gt;

### MarkInDomain  {#MarkInDomain data-text="MarkInDomain"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=135)*
<p>Matches the mark in a specific domain.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="MarkInDomain.domain">
            <td><code>domain</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MarkDomain'>MarkDomain</a></code>
            </td>
            <td><p>The mark's domain.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="MarkInDomain.mark">
            <td><code>mark</code></td>
            <td>
                <code><a class='link' href='#Mark'>Mark</a></code>
            </td>
            <td><p>The mark matcher to apply to the mark in the specified domain.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Marked  {#Marked data-text="Marked"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=116)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Marked.mask">
            <td><code>mask</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Mask to apply before comparing to the range in <code>between</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Marked.between">
            <td><code>between</code></td>
            <td>
                <code><a class='link' href='#Between'>Between</a></code>
            </td>
            <td><p>The mark is between the given range.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Marked.invert">
            <td><code>invert</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether to check for an &quot;inverse&quot; or &quot;negative&quot; match.</p>
<p>The mask is applied as normal, but the value is checked for
inequality.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Port  {#Port data-text="Port"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=64)*
<p>A matcher for transport-layer port numbers.</p>
<p><code>start</code> must &lt;= <code>end</code>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Port.start">
            <td><code>start</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The inclusive start of the port range.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Port.end">
            <td><code>end</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The inclusive end of the port range.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Port.invert">
            <td><code>invert</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether to check for an &quot;inverse&quot; or &quot;negative&quot; match.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SocketCookie  {#SocketCookie data-text="SocketCookie"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=143)*
<p>A matcher for a socket's cookie.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SocketCookie.cookie">
            <td><code>cookie</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The cookie value to compare for equality.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SocketCookie.invert">
            <td><code>invert</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether to check for an &quot;inverse&quot; or &quot;negative&quot; match.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Unmarked  {#Unmarked data-text="Unmarked"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=115)*

&lt;EMPTY&gt;



## **TABLES**

### IcmpPacket  {#IcmpPacket data-text="IcmpPacket"}


*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=99)*
<p>A matcher for ICMPv4 packets.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### Icmpv6Packet  {#Icmpv6Packet data-text="Icmpv6Packet"}


*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=102)*
<p>A matcher for ICMPv6 packets.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### TcpPacket  {#TcpPacket data-text="TcpPacket"}


*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=83)*
<p>A matcher for TCP packets.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TcpPacket.src_port">
<td><h3 id="TcpPacket.src_port" class="add-link hide-from-toc">1</h3></td>
            <td><code>src_port</code></td>
            <td>
                <code><a class='link' href='#Port'>Port</a></code>
            </td>
            <td><p>Matcher for the TCP source port.</p>
</td>
        </tr>
        <tr id="TcpPacket.dst_port">
<td><h3 id="TcpPacket.dst_port" class="add-link hide-from-toc">2</h3></td>
            <td><code>dst_port</code></td>
            <td>
                <code><a class='link' href='#Port'>Port</a></code>
            </td>
            <td><p>Matcher for the TCP destination port.</p>
</td>
        </tr>
</table>

### UdpPacket  {#UdpPacket data-text="UdpPacket"}


*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=91)*
<p>A matcher for UDP packets.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="UdpPacket.src_port">
<td><h3 id="UdpPacket.src_port" class="add-link hide-from-toc">1</h3></td>
            <td><code>src_port</code></td>
            <td>
                <code><a class='link' href='#Port'>Port</a></code>
            </td>
            <td><p>Matcher for the UDP source port.</p>
</td>
        </tr>
        <tr id="UdpPacket.dst_port">
<td><h3 id="UdpPacket.dst_port" class="add-link hide-from-toc">2</h3></td>
            <td><code>dst_port</code></td>
            <td>
                <code><a class='link' href='#Port'>Port</a></code>
            </td>
            <td><p>Matcher for the UDP destination port.</p>
</td>
        </tr>
</table>


## **UNIONS**

### AddressMatcherType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#AddressMatcherType data-text="AddressMatcherType"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=38)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="AddressMatcherType.subnet">
<td><h3 id="AddressMatcherType.subnet" class="add-link hide-from-toc">1</h3></td>
            <td><code>subnet</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a></code>
            </td>
            <td><p>The subnet that must contain the IP address in the packet header in
order for it to match.</p>
</td>
        </tr>
        <tr id="AddressMatcherType.range">
<td><h3 id="AddressMatcherType.range" class="add-link hide-from-toc">2</h3></td>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#AddressRange'>AddressRange</a></code>
            </td>
            <td><p>The range of addresses that must include the IP address in the
packet header in order for it to match.</p>
<p>The endpoints of the range must be in the same address family, and
<code>start</code> must &lt;= <code>end</code>. (Comparisons are performed on the numerical
big-endian representation of the IP address.)</p>
</td>
        </tr>
</table>

### BoundAddress [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#BoundAddress data-text="BoundAddress"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=154)*
<p>A matcher for IP addresses that might be unbound.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BoundAddress.bound">
<td><h3 id="BoundAddress.bound" class="add-link hide-from-toc">1</h3></td>
            <td><code>bound</code></td>
            <td>
                <code><a class='link' href='#Address'>Address</a></code>
            </td>
            <td><p>Matches iff the address is bound to a matching address (see <a class='link' href='#Address'>Address</a>
for matching criteria.</p>
</td>
        </tr>
        <tr id="BoundAddress.unbound">
<td><h3 id="BoundAddress.unbound" class="add-link hide-from-toc">2</h3></td>
            <td><code>unbound</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Matches iff the address is unbound.</p>
</td>
        </tr>
</table>

### BoundInterface [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#BoundInterface data-text="BoundInterface"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=28)*
<p>A matcher for network interfaces where it might be unbound (<code>BindToDevice</code>
has not been called).</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BoundInterface.bound">
<td><h3 id="BoundInterface.bound" class="add-link hide-from-toc">1</h3></td>
            <td><code>bound</code></td>
            <td>
                <code><a class='link' href='#Interface'>Interface</a></code>
            </td>
            <td><p>Matches iff the socket is bound to a matching interface (see
<a class='link' href='#Interface'>Interface</a> for matching criteria).</p>
</td>
        </tr>
        <tr id="BoundInterface.unbound">
<td><h3 id="BoundInterface.unbound" class="add-link hide-from-toc">2</h3></td>
            <td><code>unbound</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Matches iff the outgoing traffic is not bound to a device.</p>
</td>
        </tr>
</table>

### BoundPort [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#BoundPort data-text="BoundPort"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=74)*
<p>A matcher for transport-layer port numbers that might be unbound.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BoundPort.bound">
<td><h3 id="BoundPort.bound" class="add-link hide-from-toc">1</h3></td>
            <td><code>bound</code></td>
            <td>
                <code><a class='link' href='#Port'>Port</a></code>
            </td>
            <td><p>Matches iff the port is bound and matches (see <a class='link' href='#Port'>Port</a> for matching
criteria).</p>
</td>
        </tr>
        <tr id="BoundPort.unbound">
<td><h3 id="BoundPort.unbound" class="add-link hide-from-toc">2</h3></td>
            <td><code>unbound</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Matches iff the port is unbound.</p>
</td>
        </tr>
</table>

### Interface [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Interface data-text="Interface"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=13)*
<p>A matcher for network interfaces.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Interface.id">
<td><h3 id="Interface.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#InterfaceId'>InterfaceId</a></code>
            </td>
            <td><p>The ID of the interface as assigned by the netstack.</p>
</td>
        </tr>
        <tr id="Interface.name">
<td><h3 id="Interface.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#Name'>Name</a></code>
            </td>
            <td><p>The name of the interface.</p>
</td>
        </tr>
        <tr id="Interface.port_class">
<td><h3 id="Interface.port_class" class="add-link hide-from-toc">3</h3></td>
            <td><code>port_class</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net.interfaces/'>fuchsia.net.interfaces</a>/<a class='link' href='../fuchsia.net.interfaces/#PortClass'>PortClass</a></code>
            </td>
            <td><p>The port class of the interface.</p>
</td>
        </tr>
</table>

### Mark [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Mark data-text="Mark"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=113)*
<p>Matches the mark value of a packet or socket.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Mark.unmarked">
<td><h3 id="Mark.unmarked" class="add-link hide-from-toc">1</h3></td>
            <td><code>unmarked</code></td>
            <td>
                <code><a class='link' href='#Unmarked'>Unmarked</a></code>
            </td>
            <td><p>This mark domain does not have a mark.</p>
</td>
        </tr>
        <tr id="Mark.marked">
<td><h3 id="Mark.marked" class="add-link hide-from-toc">2</h3></td>
            <td><code>marked</code></td>
            <td>
                <code><a class='link' href='#Marked'>Marked</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PacketTransportProtocol [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PacketTransportProtocol data-text="PacketTransportProtocol"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=105)*
<p>A matcher for transport-layer information in packets.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketTransportProtocol.tcp">
<td><h3 id="PacketTransportProtocol.tcp" class="add-link hide-from-toc">1</h3></td>
            <td><code>tcp</code></td>
            <td>
                <code><a class='link' href='#TcpPacket'>TcpPacket</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketTransportProtocol.udp">
<td><h3 id="PacketTransportProtocol.udp" class="add-link hide-from-toc">2</h3></td>
            <td><code>udp</code></td>
            <td>
                <code><a class='link' href='#UdpPacket'>UdpPacket</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketTransportProtocol.icmp">
<td><h3 id="PacketTransportProtocol.icmp" class="add-link hide-from-toc">3</h3></td>
            <td><code>icmp</code></td>
            <td>
                <code><a class='link' href='#IcmpPacket'>IcmpPacket</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketTransportProtocol.icmpv6">
<td><h3 id="PacketTransportProtocol.icmpv6" class="add-link hide-from-toc">4</h3></td>
            <td><code>icmpv6</code></td>
            <td>
                <code><a class='link' href='#Icmpv6Packet'>Icmpv6Packet</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SocketTransportProtocol [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SocketTransportProtocol data-text="SocketTransportProtocol"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=211)*
<p>A matcher for transport-layer fields of a socket.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SocketTransportProtocol.tcp">
<td><h3 id="SocketTransportProtocol.tcp" class="add-link hide-from-toc">1</h3></td>
            <td><code>tcp</code></td>
            <td>
                <code><a class='link' href='#TcpSocket'>TcpSocket</a></code>
            </td>
            <td><p>Matches against TCP fields.</p>
</td>
        </tr>
        <tr id="SocketTransportProtocol.udp">
<td><h3 id="SocketTransportProtocol.udp" class="add-link hide-from-toc">2</h3></td>
            <td><code>udp</code></td>
            <td>
                <code><a class='link' href='#UdpSocket'>UdpSocket</a></code>
            </td>
            <td><p>Matches against UDP fields.</p>
</td>
        </tr>
</table>

### TcpSocket [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TcpSocket data-text="TcpSocket"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=163)*
<p>A matcher for TCP sockets.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TcpSocket.empty">
<td><h3 id="TcpSocket.empty" class="add-link hide-from-toc">1</h3></td>
            <td><code>empty</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Only matches against the transport protocol and nothing else.</p>
</td>
        </tr>
        <tr id="TcpSocket.src_port">
<td><h3 id="TcpSocket.src_port" class="add-link hide-from-toc">2</h3></td>
            <td><code>src_port</code></td>
            <td>
                <code><a class='link' href='#BoundPort'>BoundPort</a></code>
            </td>
            <td><p>Match against the source port of TCP sockets.</p>
</td>
        </tr>
        <tr id="TcpSocket.dst_port">
<td><h3 id="TcpSocket.dst_port" class="add-link hide-from-toc">3</h3></td>
            <td><code>dst_port</code></td>
            <td>
                <code><a class='link' href='#BoundPort'>BoundPort</a></code>
            </td>
            <td><p>Match against the destination port of TCP sockets.</p>
</td>
        </tr>
        <tr id="TcpSocket.states">
<td><h3 id="TcpSocket.states" class="add-link hide-from-toc">4</h3></td>
            <td><code>states</code></td>
            <td>
                <code><a class='link' href='#TcpState'>TcpState</a></code>
            </td>
            <td><p>The TCP socket's state must be contained in the set of states. If unset,
matches all states, just as if it was fully set.</p>
<p>The constants are structured to correspond to the enum values of
fuchsia.net.tcp.States.</p>
</td>
        </tr>
</table>

### UdpSocket [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UdpSocket data-text="UdpSocket"}
*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=191)*
<p>A matcher for UDP sockets.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UdpSocket.empty">
<td><h3 id="UdpSocket.empty" class="add-link hide-from-toc">1</h3></td>
            <td><code>empty</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>Only matches against the transport protocol and nothing else.</p>
</td>
        </tr>
        <tr id="UdpSocket.src_port">
<td><h3 id="UdpSocket.src_port" class="add-link hide-from-toc">2</h3></td>
            <td><code>src_port</code></td>
            <td>
                <code><a class='link' href='#BoundPort'>BoundPort</a></code>
            </td>
            <td><p>Match against the source port of UDP sockets.</p>
</td>
        </tr>
        <tr id="UdpSocket.dst_port">
<td><h3 id="UdpSocket.dst_port" class="add-link hide-from-toc">3</h3></td>
            <td><code>dst_port</code></td>
            <td>
                <code><a class='link' href='#BoundPort'>BoundPort</a></code>
            </td>
            <td><p>Match against the destination port of UDP sockets.</p>
</td>
        </tr>
        <tr id="UdpSocket.states">
<td><h3 id="UdpSocket.states" class="add-link hide-from-toc">4</h3></td>
            <td><code>states</code></td>
            <td>
                <code><a class='link' href='#UdpState'>UdpState</a></code>
            </td>
            <td><p>The UDP socket's state must be contained in the set of states.</p>
<p>If unset, matches all states, just as if it was fully set.</p>
</td>
        </tr>
</table>


## **BITS**

### TcpState [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TcpState data-text="TcpState"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=175)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TcpState.ESTABLISHED">
<td><h3 id="TcpState.ESTABLISHED" class="add-link hide-from-toc">ESTABLISHED</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="TcpState.SYN_SENT">
<td><h3 id="TcpState.SYN_SENT" class="add-link hide-from-toc">SYN_SENT</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="TcpState.SYN_RECV">
<td><h3 id="TcpState.SYN_RECV" class="add-link hide-from-toc">SYN_RECV</h3></td>
            <td>4</td>
            <td></td>
        </tr>
        <tr id="TcpState.FIN_WAIT1">
<td><h3 id="TcpState.FIN_WAIT1" class="add-link hide-from-toc">FIN_WAIT1</h3></td>
            <td>8</td>
            <td></td>
        </tr>
        <tr id="TcpState.FIN_WAIT2">
<td><h3 id="TcpState.FIN_WAIT2" class="add-link hide-from-toc">FIN_WAIT2</h3></td>
            <td>16</td>
            <td></td>
        </tr>
        <tr id="TcpState.TIME_WAIT">
<td><h3 id="TcpState.TIME_WAIT" class="add-link hide-from-toc">TIME_WAIT</h3></td>
            <td>32</td>
            <td></td>
        </tr>
        <tr id="TcpState.CLOSE">
<td><h3 id="TcpState.CLOSE" class="add-link hide-from-toc">CLOSE</h3></td>
            <td>64</td>
            <td></td>
        </tr>
        <tr id="TcpState.CLOSE_WAIT">
<td><h3 id="TcpState.CLOSE_WAIT" class="add-link hide-from-toc">CLOSE_WAIT</h3></td>
            <td>128</td>
            <td></td>
        </tr>
        <tr id="TcpState.LAST_ACK">
<td><h3 id="TcpState.LAST_ACK" class="add-link hide-from-toc">LAST_ACK</h3></td>
            <td>256</td>
            <td></td>
        </tr>
        <tr id="TcpState.LISTEN">
<td><h3 id="TcpState.LISTEN" class="add-link hide-from-toc">LISTEN</h3></td>
            <td>512</td>
            <td></td>
        </tr>
        <tr id="TcpState.CLOSING">
<td><h3 id="TcpState.CLOSING" class="add-link hide-from-toc">CLOSING</h3></td>
            <td>1024</td>
            <td></td>
        </tr>
</table>

### UdpState [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#UdpState data-text="UdpState"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.matchers/matchers.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.matchers/matchers.fidl;l=202)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="UdpState.BOUND">
<td><h3 id="UdpState.BOUND" class="add-link hide-from-toc">BOUND</h3></td>
            <td>1</td>
            <td><p>The UDP socket is bound but not connected.</p>
</td>
        </tr>
        <tr id="UdpState.CONNECTED">
<td><h3 id="UdpState.CONNECTED" class="add-link hide-from-toc">CONNECTED</h3></td>
            <td>2</td>
            <td><p>The UDP socket is explicitly connected.</p>
</td>
        </tr>
</table>


