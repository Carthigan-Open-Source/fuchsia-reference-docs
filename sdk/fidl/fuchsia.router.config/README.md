[TOC]

# fuchsia.router.config


## **PROTOCOLS**

## RouterAdmin {#RouterAdmin}
*Defined in [fuchsia.router.config/services.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/services.fidl;l=22)*

<p>RouterAdmin provides APIs for administering the router.</p>

### AddDnsEntry {#fuchsia.router.config/RouterAdmin.AddDnsEntry}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>entry</code></td>
            <td>
                <code><a class='link' href='#DnsForwarderEntry'>DnsForwarderEntry</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>entry_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### CreateLan {#fuchsia.router.config/RouterAdmin.CreateLan}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>vlan</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>ports</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### CreateWan {#fuchsia.router.config/RouterAdmin.CreateWan}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>vlan</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>ports</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### CreateWlanNetwork {#fuchsia.router.config/RouterAdmin.CreateWlanNetwork}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>network</code></td>
            <td>
                <code><a class='link' href='#WlanNetwork'>WlanNetwork</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### DeleteDhcpReservation {#fuchsia.router.config/RouterAdmin.DeleteDhcpReservation}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reservation_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### DeleteDmzHost {#fuchsia.router.config/RouterAdmin.DeleteDmzHost}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### DeleteDnsEntry {#fuchsia.router.config/RouterAdmin.DeleteDnsEntry}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>entry_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### DeleteFilter {#fuchsia.router.config/RouterAdmin.DeleteFilter}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### DeleteIpv6PinHole {#fuchsia.router.config/RouterAdmin.DeleteIpv6PinHole}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### DeletePortForward {#fuchsia.router.config/RouterAdmin.DeletePortForward}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### DeletePortTrigger {#fuchsia.router.config/RouterAdmin.DeletePortTrigger}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### DeleteRoute {#fuchsia.router.config/RouterAdmin.DeleteRoute}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>route_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### DeleteWlanNetwork {#fuchsia.router.config/RouterAdmin.DeleteWlanNetwork}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>network_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### RemoveLan {#fuchsia.router.config/RouterAdmin.RemoveLan}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### RemoveWan {#fuchsia.router.config/RouterAdmin.RemoveWan}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>wan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetDhcpAddressPool {#fuchsia.router.config/RouterAdmin.SetDhcpAddressPool}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr><tr>
            <td><code>pool</code></td>
            <td>
                <code><a class='link' href='#AddressPool'>AddressPool</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetDhcpReservation {#fuchsia.router.config/RouterAdmin.SetDhcpReservation}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr><tr>
            <td><code>reservation</code></td>
            <td>
                <code><a class='link' href='#DhcpReservation'>DhcpReservation</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reservation_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetDhcpServerOptions {#fuchsia.router.config/RouterAdmin.SetDhcpServerOptions}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#DhcpServerOptions'>DhcpServerOptions</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetDmzHost {#fuchsia.router.config/RouterAdmin.SetDmzHost}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule</code></td>
            <td>
                <code><a class='link' href='#DmzHost'>DmzHost</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetDnsForwarder {#fuchsia.router.config/RouterAdmin.SetDnsForwarder}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#DnsForwarderConfig'>DnsForwarderConfig</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetDnsResolver {#fuchsia.router.config/RouterAdmin.SetDnsResolver}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#DnsResolverConfig'>DnsResolverConfig</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetFilter {#fuchsia.router.config/RouterAdmin.SetFilter}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule</code></td>
            <td>
                <code><a class='link' href='#FilterRule'>FilterRule</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetIpv6PinHole {#fuchsia.router.config/RouterAdmin.SetIpv6PinHole}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule</code></td>
            <td>
                <code><a class='link' href='#Ipv6PinHoleRule'>Ipv6PinHoleRule</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetLanProperties {#fuchsia.router.config/RouterAdmin.SetLanProperties}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr><tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#LanProperties'>LanProperties</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetPortForward {#fuchsia.router.config/RouterAdmin.SetPortForward}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule</code></td>
            <td>
                <code><a class='link' href='#PortForwardingRule'>PortForwardingRule</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetPortTrigger {#fuchsia.router.config/RouterAdmin.SetPortTrigger}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule</code></td>
            <td>
                <code><a class='link' href='#PortTriggerRule'>PortTriggerRule</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetRoute {#fuchsia.router.config/RouterAdmin.SetRoute}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>route</code></td>
            <td>
                <code><a class='link' href='#Route'>Route</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetSecurityFeatures {#fuchsia.router.config/RouterAdmin.SetSecurityFeatures}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>features</code></td>
            <td>
                <code><a class='link' href='#SecurityFeatures'>SecurityFeatures</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetSystemConfig {#fuchsia.router.config/RouterAdmin.SetSystemConfig}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#SystemConfig'>SystemConfig</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetWanProperties {#fuchsia.router.config/RouterAdmin.SetWanProperties}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>wan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr><tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#WanProperties'>WanProperties</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### UpdateRouteMetric {#fuchsia.router.config/RouterAdmin.UpdateRouteMetric}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>route_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr><tr>
            <td><code>metric</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

## RouterState {#RouterState}
*Defined in [fuchsia.router.config/services.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/services.fidl;l=91)*

<p>RouterState provide APIs for querying the router state.</p>

### GetDevice {#fuchsia.router.config/RouterState.GetDevice}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#Device'>Device</a></code>
            </td>
        </tr></table>

### GetDhcpConfig {#fuchsia.router.config/RouterState.GetDhcpConfig}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dhcp_config</code></td>
            <td>
                <code><a class='link' href='#DhcpServerConfig'>DhcpServerConfig</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetDmzHost {#fuchsia.router.config/RouterState.GetDmzHost}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule</code></td>
            <td>
                <code><a class='link' href='#DmzHost'>DmzHost</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetDnsForwarder {#fuchsia.router.config/RouterState.GetDnsForwarder}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dns_forwarder</code></td>
            <td>
                <code><a class='link' href='#DnsForwarder'>DnsForwarder</a></code>
            </td>
        </tr></table>

### GetDnsResolver {#fuchsia.router.config/RouterState.GetDnsResolver}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dns_resolver</code></td>
            <td>
                <code><a class='link' href='#DnsResolverConfig'>DnsResolverConfig</a></code>
            </td>
        </tr></table>

### GetFilter {#fuchsia.router.config/RouterState.GetFilter}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule</code></td>
            <td>
                <code><a class='link' href='#FilterRule'>FilterRule</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetFilters {#fuchsia.router.config/RouterState.GetFilters}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>port_filter_rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#FilterRule'>FilterRule</a>&gt;</code>
            </td>
        </tr></table>

### GetIpv6PinHole {#fuchsia.router.config/RouterState.GetIpv6PinHole}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule</code></td>
            <td>
                <code><a class='link' href='#Ipv6PinHoleRule'>Ipv6PinHoleRule</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetIpv6PinHoles {#fuchsia.router.config/RouterState.GetIpv6PinHoles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pinhole_rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Ipv6PinHoleRule'>Ipv6PinHoleRule</a>&gt;</code>
            </td>
        </tr></table>

### GetLan {#fuchsia.router.config/RouterState.GetLan}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lan_lif</code></td>
            <td>
                <code><a class='link' href='#Lif'>Lif</a></code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetLanPorts {#fuchsia.router.config/RouterState.GetLanPorts}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>port_ids</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetLanProperties {#fuchsia.router.config/RouterState.GetLanProperties}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#LanProperties'>LanProperties</a></code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetLans {#fuchsia.router.config/RouterState.GetLans}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lans</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Lif'>Lif</a>&gt;</code>
            </td>
        </tr></table>

### GetPort {#fuchsia.router.config/RouterState.GetPort}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>port_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>port</code></td>
            <td>
                <code><a class='link' href='#Port'>Port</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetPortForward {#fuchsia.router.config/RouterState.GetPortForward}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule</code></td>
            <td>
                <code><a class='link' href='#PortForwardingRule'>PortForwardingRule</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetPortForwards {#fuchsia.router.config/RouterState.GetPortForwards}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>port_forward_rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PortForwardingRule'>PortForwardingRule</a>&gt;</code>
            </td>
        </tr></table>

### GetPortTrigger {#fuchsia.router.config/RouterState.GetPortTrigger}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule</code></td>
            <td>
                <code><a class='link' href='#PortTriggerRule'>PortTriggerRule</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetPortTriggers {#fuchsia.router.config/RouterState.GetPortTriggers}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>port_trigger_rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PortTriggerRule'>PortTriggerRule</a>&gt;</code>
            </td>
        </tr></table>

### GetPorts {#fuchsia.router.config/RouterState.GetPorts}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Port'>Port</a>&gt;</code>
            </td>
        </tr></table>

### GetRadios {#fuchsia.router.config/RouterState.GetRadios}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>radios</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Radio'>Radio</a>&gt;</code>
            </td>
        </tr></table>

### GetRoute {#fuchsia.router.config/RouterState.GetRoute}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>route_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>route</code></td>
            <td>
                <code><a class='link' href='#Route'>Route</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetRoutes {#fuchsia.router.config/RouterState.GetRoutes}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>routes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Route'>Route</a>&gt;</code>
            </td>
        </tr></table>

### GetSecurityFeatures {#fuchsia.router.config/RouterState.GetSecurityFeatures}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>features</code></td>
            <td>
                <code><a class='link' href='#SecurityFeatures'>SecurityFeatures</a></code>
            </td>
        </tr></table>

### GetSystemConfig {#fuchsia.router.config/RouterState.GetSystemConfig}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#SystemConfig'>SystemConfig</a></code>
            </td>
        </tr></table>

### GetWan {#fuchsia.router.config/RouterState.GetWan}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>wan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>wan_lif</code></td>
            <td>
                <code><a class='link' href='#Lif'>Lif</a></code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetWanPorts {#fuchsia.router.config/RouterState.GetWanPorts}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>wan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>port_ids</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetWanProperties {#fuchsia.router.config/RouterState.GetWanProperties}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>wan_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#WanProperties'>WanProperties</a></code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetWans {#fuchsia.router.config/RouterState.GetWans}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>wans</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Lif'>Lif</a>&gt;</code>
            </td>
        </tr></table>

### GetWlanNetworks {#fuchsia.router.config/RouterState.GetWlanNetworks}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>networks</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanNetwork'>WlanNetwork</a>&gt;</code>
            </td>
        </tr></table>

### OnChange {#fuchsia.router.config/RouterState.OnChange}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Event'>Event</a>&gt;</code>
            </td>
        </tr></table>

## RouterSystem {#RouterSystem}
*Defined in [fuchsia.router.config/services.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/services.fidl;l=82)*

<p>RouterSystem provides APIs for managing features that are considered crytical for the system.
For example, setting filter rules that come into effect on startup.</p>

### DeleteAcl {#fuchsia.router.config/RouterSystem.DeleteAcl}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>acl_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetAcl {#fuchsia.router.config/RouterSystem.GetAcl}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>acl_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>acl</code></td>
            <td>
                <code><a class='link' href='#SystemAcl'>SystemAcl</a></code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### GetAcls {#fuchsia.router.config/RouterSystem.GetAcls}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>

### SetAcl {#fuchsia.router.config/RouterSystem.SetAcl}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rule</code></td>
            <td>
                <code><a class='link' href='#SystemAcl'>SystemAcl</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>acl_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>



## **STRUCTS**

### AddressPool {#AddressPool}
*Defined in [fuchsia.router.config/lan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/lan.fidl;l=20)*

<p>Range of addresses in the interface subnet available for DHCP assignment.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddressPool.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AddressPool.from">
            <td><code>from</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AddressPool.to">
            <td><code>to</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Channel {#Channel}
*Defined in [fuchsia.router.config/wireless.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wireless.fidl;l=25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Channel.ch">
            <td><code>ch</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ChannelNumber'>ChannelNumber</a>&gt;[2]</code>
            </td>
            <td><p>[0] is primary channel, [1] (if provided) is secondary for HT/VHT.</p>
</td>
            <td>No default</td>
        </tr><tr id="Channel.width">
            <td><code>width</code></td>
            <td>
                <code><a class='link' href='#ChannelWidth'>ChannelWidth</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DhcpReservation {#DhcpReservation}
*Defined in [fuchsia.router.config/lan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/lan.fidl;l=41)*

<p>DhcpReservation hold a mac to address DHCP association.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DhcpReservation.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DhcpReservation.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DhcpReservation.address">
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DhcpReservation.mac">
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DhcpServerConfig {#DhcpServerConfig}
*Defined in [fuchsia.router.config/lan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/lan.fidl;l=48)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DhcpServerConfig.options">
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#DhcpServerOptions'>DhcpServerOptions</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DhcpServerConfig.pool">
            <td><code>pool</code></td>
            <td>
                <code><a class='link' href='#AddressPool'>AddressPool</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DhcpServerConfig.reservations">
            <td><code>reservations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DhcpReservation'>DhcpReservation</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DmzHost {#DmzHost}
*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=110)*

<p>DmzHost is a LAN host that receives all incoming tcp/udp packets that do not match any other rule.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DmzHost.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DmzHost.enabled">
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DmzHost.wan_addr">
            <td><code>wan_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DmzHost.lan_addr">
            <td><code>lan_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DnsForwarder {#DnsForwarder}
*Defined in [fuchsia.router.config/dns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/dns.fidl;l=51)*

<p>DNSForwarder the device DNS Forwarder configuration.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DnsForwarder.config">
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#DnsForwarderConfig'>DnsForwarderConfig</a></code>
            </td>
            <td><p>Forwarder configuration.</p>
</td>
            <td>No default</td>
        </tr><tr id="DnsForwarder.resolver">
            <td><code>resolver</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DnsForwarderEntry'>DnsForwarderEntry</a>&gt;</code>
            </td>
            <td><p>Local Names.</p>
</td>
            <td>No default</td>
        </tr><tr id="DnsForwarder.interfaces">
            <td><code>interfaces</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Id'>Id</a>&gt;</code>
            </td>
            <td><p>Interfaces where the DNS forwarder is enabled.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### DnsForwarderConfig {#DnsForwarderConfig}
*Defined in [fuchsia.router.config/dns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/dns.fidl;l=37)*

<p>DNSForwarderConfig is the device DNS Forwarder configuration.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DnsForwarderConfig.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DnsForwarderConfig.search">
            <td><code>search</code></td>
            <td>
                <code><a class='link' href='#DnsSearch'>DnsSearch</a></code>
            </td>
            <td><p>Upstream DNS server.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### DnsForwarderEntry {#DnsForwarderEntry}
*Defined in [fuchsia.router.config/dns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/dns.fidl;l=44)*

<p>DNSForwarder entry is a name - address mapping.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DnsForwarderEntry.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DnsForwarderEntry.address">
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DnsForwarderEntry.names">
            <td><code>names</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DnsResolverConfig {#DnsResolverConfig}
*Defined in [fuchsia.router.config/dns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/dns.fidl;l=28)*

<p>DnsResolverConfig is the device DNS Resolver configuration.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DnsResolverConfig.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DnsResolverConfig.search">
            <td><code>search</code></td>
            <td>
                <code><a class='link' href='#DnsSearch'>DnsSearch</a></code>
            </td>
            <td><p>DNS search configuration.</p>
</td>
            <td>No default</td>
        </tr><tr id="DnsResolverConfig.policy">
            <td><code>policy</code></td>
            <td>
                <code><a class='link' href='#DnsPolicy'>DnsPolicy</a></code>
            </td>
            <td><p>DNS configuration merge policy.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### DnsSearch {#DnsSearch}
*Defined in [fuchsia.router.config/dns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/dns.fidl;l=9)*

<p>DnsSearch is the device DNS search configuration.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DnsSearch.servers">
            <td><code>servers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a>&gt;</code>
            </td>
            <td><p>List of DNS servers to consult.</p>
</td>
            <td>No default</td>
        </tr><tr id="DnsSearch.domain_name">
            <td><code>domain_name</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>Domain to add to non fully qualified domain names.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Error {#Error}
*Defined in [fuchsia.router.config/services.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/services.fidl;l=15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Error.code">
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#ErrorCode'>ErrorCode</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Error.description">
            <td><code>description</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FilterRule {#FilterRule}
*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=57)*

<p>Filter rule is applied on the LAN side; it allows blocking traffic from LAN to WAN.
Normally, all traffic from LAN to WAN is allowed. By applying filter rules, it is possible to
selectively block traffic from LAN devices to services on the WAN side.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FilterRule.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FilterRule.action">
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#FilterAction'>FilterAction</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FilterRule.selector">
            <td><code>selector</code></td>
            <td>
                <code><a class='link' href='#FlowSelector'>FlowSelector</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Id {#Id}
*Defined in [fuchsia.router.config/common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/common.fidl;l=9)*

<p>Represents a unique identifier for each element at specific version.
eg. LIF, rules, reservations, clients, etc.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Id.uuid">
            <td><code>uuid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td><p>Time-independent unique identifier of the element.</p>
</td>
            <td>No default</td>
        </tr><tr id="Id.version">
            <td><code>version</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Represents a specific config at a point in time in the global config
database. Incremented monotonically at each change.
For any new change requested by the client, this must match the latest
value in the database, otherwise the change will be rejected.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Ipv6PinHoleRule {#Ipv6PinHoleRule}
*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=100)*

<p>IPv6 firewall pinholes create a hole in the IPv6 firewall.
It will allow traffic from source_address, destined to the indicated ports to pass
from WAN to LAN.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ipv6PinHoleRule.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Ipv6PinHoleRule.nickname">
            <td><code>nickname</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Ipv6PinHoleRule.enabled">
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Ipv6PinHoleRule.source_address">
            <td><code>source_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6Address'>Ipv6Address</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Ipv6PinHoleRule.ports">
            <td><code>ports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PortRange'>PortRange</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Ipv6PinHoleRule.protocol">
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#Protocol'>Protocol</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Port {#Port}
*Defined in [fuchsia.router.config/routercfg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/routercfg.fidl;l=69)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Port.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Port.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Port.path">
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PortForwardingRule {#PortForwardingRule}
*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=66)*

<p>Port Forwarding allows remote (WAN) devices to connect to a service hosted on a LAN device.
It forwards all WAN packets (or only those from the optional source_address), destined to any of
the incoming ports, to the target address and port. Target address must be on one of the LANs.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PortForwardingRule.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortForwardingRule.name">
            <td><code>name</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortForwardingRule.enabled">
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortForwardingRule.source_address">
            <td><code>source_address</code></td>
            <td>
                <code><a class='link' href='#CidrAddress'>CidrAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortForwardingRule.destination_ports">
            <td><code>destination_ports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PortRange'>PortRange</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortForwardingRule.target_address">
            <td><code>target_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortForwardingRule.target_port">
            <td><code>target_port</code></td>
            <td>
                <code><a class='link' href='#port_number'>port_number</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortForwardingRule.protocol">
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#Protocol'>Protocol</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PortRange {#PortRange}
*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PortRange.from">
            <td><code>from</code></td>
            <td>
                <code><a class='link' href='#port_number'>port_number</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortRange.to">
            <td><code>to</code></td>
            <td>
                <code><a class='link' href='#port_number'>port_number</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PortTriggerRule {#PortTriggerRule}
*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=88)*

<p>Port Triggering provides similar functionality to Port Forwarding. The difference is that it is
the target device that enables the port forwarding functionality.
The target device is not known in advance, and port forwarding is disabled. The first local
device to send traffic to the trigger port becomes the target device, and enables port
forwarding. WAN traffic comming to any of the incoming ports will be forwarded to the trigger
port on the target device.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PortTriggerRule.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortTriggerRule.name">
            <td><code>name</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortTriggerRule.enabled">
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortTriggerRule.incoming_ports">
            <td><code>incoming_ports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PortRange'>PortRange</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortTriggerRule.protocol">
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#Protocol'>Protocol</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PortTriggerRule.trigger_port">
            <td><code>trigger_port</code></td>
            <td>
                <code><a class='link' href='#port_number'>port_number</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Radio {#Radio}
*Defined in [fuchsia.router.config/wireless.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wireless.fidl;l=31)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Radio.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Radio.phy">
            <td><code>phy</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Radio.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#Channel'>Channel</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Regulatory {#Regulatory}
*Defined in [fuchsia.router.config/wireless.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wireless.fidl;l=47)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Regulatory.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Regulatory.county_code">
            <td><code>county_code</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Route {#Route}
*Defined in [fuchsia.router.config/route.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/route.fidl;l=15)*

<p>Route hold a routeing table entry.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Route.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Route.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Route.subnet">
            <td><code>subnet</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Route.metric">
            <td><code>metric</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Route.gateway">
            <td><code>gateway</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Route.if_id">
            <td><code>if_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanNetwork {#WlanNetwork}
*Defined in [fuchsia.router.config/wireless.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wireless.fidl;l=39)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanNetwork.element">
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanNetwork.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanNetwork.psk">
            <td><code>psk</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanNetwork.radio_phys">
            <td><code>radio_phys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Id'>Id</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanNetwork.enable_band_steering">
            <td><code>enable_band_steering</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AclAction {#AclAction}
Type: <code>uint32</code>

*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=117)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AclAction.PERMIT">
            <td><code>PERMIT</code></td>
            <td><code>1</code></td>
            <td><p>Allows traffic to pass.</p>
</td>
        </tr><tr id="AclAction.DENY">
            <td><code>DENY</code></td>
            <td><code>2</code></td>
            <td><p>Blocks traffic, dropping the packets.</p>
</td>
        </tr><tr id="AclAction.REDIRECT">
            <td><code>REDIRECT</code></td>
            <td><code>3</code></td>
            <td><p>Redirects packets to the destination port.</p>
</td>
        </tr></table>

### AclType {#AclType}
Type: <code>uint32</code>

*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=126)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AclType.INGRESS">
            <td><code>INGRESS</code></td>
            <td><code>1</code></td>
            <td><p>Ingress ACL is applied on the ingress port, before packet enters the forwarding path.</p>
</td>
        </tr><tr id="AclType.EGRESS">
            <td><code>EGRESS</code></td>
            <td><code>2</code></td>
            <td><p>Egress ACL is applied on the egress port, after packet has passed the forwarding path.</p>
</td>
        </tr></table>

### ChannelWidth {#ChannelWidth}
Type: <code>uint32</code>

*Defined in [fuchsia.router.config/wireless.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wireless.fidl;l=7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ChannelWidth.AUTO">
            <td><code>AUTO</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="ChannelWidth.WIDTH_20_MHZ">
            <td><code>WIDTH_20_MHZ</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="ChannelWidth.WIDTH_40_MHZ">
            <td><code>WIDTH_40_MHZ</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="ChannelWidth.WIDTH_80_MHZ">
            <td><code>WIDTH_80_MHZ</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="ChannelWidth.WIDTH_160_MHZ">
            <td><code>WIDTH_160_MHZ</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>

### DnsPolicy {#DnsPolicy}
Type: <code>uint32</code>

*Defined in [fuchsia.router.config/dns.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/dns.fidl;l=17)*

<p>DnsPolicy is the DNS merge policy to use.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DnsPolicy.NOT_SET">
            <td><code>NOT_SET</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="DnsPolicy.STATIC">
            <td><code>STATIC</code></td>
            <td><code>1</code></td>
            <td><p>Can not be replaced by dynamically learned DNS configuration, will overwrite existing configuration.</p>
</td>
        </tr><tr id="DnsPolicy.REPLACEABLE">
            <td><code>REPLACEABLE</code></td>
            <td><code>2</code></td>
            <td><p>Can be replaced by dynamically learned DNS configuration, will not overwrite existing configuration.</p>
</td>
        </tr><tr id="DnsPolicy.MERGE">
            <td><code>MERGE</code></td>
            <td><code>3</code></td>
            <td><p>Will merge with existing configuration.</p>
</td>
        </tr></table>

### ErrorCode {#ErrorCode}
Type: <code>uint32</code>

*Defined in [fuchsia.router.config/services.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/services.fidl;l=7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ErrorCode.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="ErrorCode.NOT_FOUND">
            <td><code>NOT_FOUND</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="ErrorCode.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="ErrorCode.INVALID_ARGS">
            <td><code>INVALID_ARGS</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="ErrorCode.ALREADY_EXISTS">
            <td><code>ALREADY_EXISTS</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr></table>

### FilterAction {#FilterAction}
Type: <code>uint32</code>

*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=39)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FilterAction.DROP">
            <td><code>DROP</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="FilterAction.ALLOW">
            <td><code>ALLOW</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### LifType {#LifType}
Type: <code>uint32</code>

*Defined in [fuchsia.router.config/routercfg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/routercfg.fidl;l=49)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LifType.INVALID">
            <td><code>INVALID</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="LifType.WAN">
            <td><code>WAN</code></td>
            <td><code>1</code></td>
            <td><p>WAN interfaces, by default, will not be allowed to start a DHCP server.
The default is interface up, DHCP client enabled. IPv6 SLAAC.</p>
</td>
        </tr><tr id="LifType.LAN">
            <td><code>LAN</code></td>
            <td><code>2</code></td>
            <td><p>LAN interface by default is up with the ports are up and bridged together, until an IP is statically
configured. A DHCP server can be started or not.</p>
</td>
        </tr><tr id="LifType.LAG">
            <td><code>LAG</code></td>
            <td><code>3</code></td>
            <td><p>LAG interface is a Link aggregation interface.</p>
</td>
        </tr></table>

### Protocol {#Protocol}
Type: <code>uint32</code>

*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=33)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Protocol.BOTH">
            <td><code>BOTH</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Protocol.TCP">
            <td><code>TCP</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="Protocol.UDP">
            <td><code>UDP</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### WanAddressMethod {#WanAddressMethod}
Type: <code>uint32</code>

*Defined in [fuchsia.router.config/wan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wan.fidl;l=16)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WanAddressMethod.AUTOMATIC">
            <td><code>AUTOMATIC</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="WanAddressMethod.MANUAL">
            <td><code>MANUAL</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### WanConnection {#WanConnection}
Type: <code>uint32</code>

*Defined in [fuchsia.router.config/wan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wan.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WanConnection.DIRECT">
            <td><code>DIRECT</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="WanConnection.PPPoE">
            <td><code>PPPoE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="WanConnection.PPTP">
            <td><code>PPTP</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="WanConnection.L2TP">
            <td><code>L2TP</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>

### WanIpV6ConnectionMode {#WanIpV6ConnectionMode}
Type: <code>uint32</code>

*Defined in [fuchsia.router.config/wan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wan.fidl;l=21)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WanIpV6ConnectionMode.STATIC">
            <td><code>STATIC</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="WanIpV6ConnectionMode.PASSTHROUGH">
            <td><code>PASSTHROUGH</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="WanIpV6ConnectionMode.DELEGATION">
            <td><code>DELEGATION</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### CidrAddress {#CidrAddress}


*Defined in [fuchsia.router.config/wan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wan.fidl;l=31)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="CidrAddress.address">
            <td>1</td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
        </tr><tr id="CidrAddress.prefix_length">
            <td>2</td>
            <td><code>prefix_length</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr></table>

### Credentials {#Credentials}


*Defined in [fuchsia.router.config/wan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wan.fidl;l=36)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Credentials.user">
            <td>1</td>
            <td><code>user</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="Credentials.password">
            <td>2</td>
            <td><code>password</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### Device {#Device}


*Defined in [fuchsia.router.config/routercfg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/routercfg.fidl;l=12)*

<p>Device is comprised of a device topology and the device features.
The device topology defines the WAN and LAN interfaces provisioned, indicating
which physical ports are part of an interface, as well as the parameters of the interface.
The device features define the device configuration, and the security and routing features
configured.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Device.version">
            <td>1</td>
            <td><code>version</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr><tr id="Device.topology">
            <td>2</td>
            <td><code>topology</code></td>
            <td>
                <code><a class='link' href='#Topology'>Topology</a></code>
            </td>
            <td></td>
        </tr><tr id="Device.config">
            <td>3</td>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#DeviceConfig'>DeviceConfig</a></code>
            </td>
            <td></td>
        </tr></table>

### DeviceConfig {#DeviceConfig}


*Defined in [fuchsia.router.config/routercfg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/routercfg.fidl;l=83)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DeviceConfig.system">
            <td>1</td>
            <td><code>system</code></td>
            <td>
                <code><a class='link' href='#SystemConfig'>SystemConfig</a></code>
            </td>
            <td></td>
        </tr><tr id="DeviceConfig.dns_resolver">
            <td>2</td>
            <td><code>dns_resolver</code></td>
            <td>
                <code><a class='link' href='#DnsResolverConfig'>DnsResolverConfig</a></code>
            </td>
            <td></td>
        </tr><tr id="DeviceConfig.dns_forwarder">
            <td>3</td>
            <td><code>dns_forwarder</code></td>
            <td>
                <code><a class='link' href='#DnsForwarder'>DnsForwarder</a></code>
            </td>
            <td></td>
        </tr><tr id="DeviceConfig.routing_features">
            <td>4</td>
            <td><code>routing_features</code></td>
            <td>
                <code><a class='link' href='#RoutingFeatures'>RoutingFeatures</a></code>
            </td>
            <td></td>
        </tr><tr id="DeviceConfig.routes">
            <td>5</td>
            <td><code>routes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Route'>Route</a>&gt;</code>
            </td>
            <td></td>
        </tr><tr id="DeviceConfig.security_features">
            <td>6</td>
            <td><code>security_features</code></td>
            <td>
                <code><a class='link' href='#SecurityFeatures'>SecurityFeatures</a></code>
            </td>
            <td></td>
        </tr><tr id="DeviceConfig.dmz_host">
            <td>7</td>
            <td><code>dmz_host</code></td>
            <td>
                <code><a class='link' href='#DmzHost'>DmzHost</a></code>
            </td>
            <td></td>
        </tr><tr id="DeviceConfig.port_trigger_rulesr">
            <td>8</td>
            <td><code>port_trigger_rulesr</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PortTriggerRule'>PortTriggerRule</a>&gt;</code>
            </td>
            <td></td>
        </tr><tr id="DeviceConfig.port_forwarding_rules">
            <td>9</td>
            <td><code>port_forwarding_rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PortForwardingRule'>PortForwardingRule</a>&gt;</code>
            </td>
            <td></td>
        </tr><tr id="DeviceConfig.filtering_rules">
            <td>10</td>
            <td><code>filtering_rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#FilterRule'>FilterRule</a>&gt;</code>
            </td>
            <td></td>
        </tr><tr id="DeviceConfig.pin_hole_rules">
            <td>11</td>
            <td><code>pin_hole_rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Ipv6PinHoleRule'>Ipv6PinHoleRule</a>&gt;</code>
            </td>
            <td></td>
        </tr></table>

### DhcpServerOptions {#DhcpServerOptions}


*Defined in [fuchsia.router.config/lan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/lan.fidl;l=26)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DhcpServerOptions.element">
            <td>1</td>
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
        </tr><tr id="DhcpServerOptions.lease_time_sec">
            <td>2</td>
            <td><code>lease_time_sec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="DhcpServerOptions.default_gateway">
            <td>3</td>
            <td><code>default_gateway</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td></td>
        </tr><tr id="DhcpServerOptions.dns_server">
            <td>4</td>
            <td><code>dns_server</code></td>
            <td>
                <code><a class='link' href='#DnsSearch'>DnsSearch</a></code>
            </td>
            <td></td>
        </tr><tr id="DhcpServerOptions.enable">
            <td>5</td>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr></table>

### FlowSelector {#FlowSelector}


*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=46)*

<p>FlowSelector is the set of packet selectors defining a traffic flow.
a not specified selector represents a match all.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="FlowSelector.src_address">
            <td>1</td>
            <td><code>src_address</code></td>
            <td>
                <code><a class='link' href='#CidrAddress'>CidrAddress</a></code>
            </td>
            <td></td>
        </tr><tr id="FlowSelector.src_ports">
            <td>2</td>
            <td><code>src_ports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PortRange'>PortRange</a>&gt;</code>
            </td>
            <td></td>
        </tr><tr id="FlowSelector.dst_address">
            <td>3</td>
            <td><code>dst_address</code></td>
            <td>
                <code><a class='link' href='#CidrAddress'>CidrAddress</a></code>
            </td>
            <td></td>
        </tr><tr id="FlowSelector.dst_ports">
            <td>4</td>
            <td><code>dst_ports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PortRange'>PortRange</a>&gt;</code>
            </td>
            <td></td>
        </tr><tr id="FlowSelector.protocol">
            <td>5</td>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#Protocol'>Protocol</a></code>
            </td>
            <td></td>
        </tr></table>

### L2tp {#L2tp}


*Defined in [fuchsia.router.config/wan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wan.fidl;l=50)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="L2tp.credentials">
            <td>1</td>
            <td><code>credentials</code></td>
            <td>
                <code><a class='link' href='#Credentials'>Credentials</a></code>
            </td>
            <td></td>
        </tr><tr id="L2tp.server">
            <td>2</td>
            <td><code>server</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
        </tr></table>

### LanProperties {#LanProperties}


*Defined in [fuchsia.router.config/lan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/lan.fidl;l=10)*

<p>LanProperties holds the configuration associated with a LAN interface.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="LanProperties.address_v4">
            <td>1</td>
            <td><code>address_v4</code></td>
            <td>
                <code><a class='link' href='#CidrAddress'>CidrAddress</a></code>
            </td>
            <td></td>
        </tr><tr id="LanProperties.enable_dhcp_server">
            <td>2</td>
            <td><code>enable_dhcp_server</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="LanProperties.dhcp_config">
            <td>3</td>
            <td><code>dhcp_config</code></td>
            <td>
                <code><a class='link' href='#DhcpServerConfig'>DhcpServerConfig</a></code>
            </td>
            <td></td>
        </tr><tr id="LanProperties.address_v6">
            <td>4</td>
            <td><code>address_v6</code></td>
            <td>
                <code><a class='link' href='#CidrAddress'>CidrAddress</a></code>
            </td>
            <td></td>
        </tr><tr id="LanProperties.enable_dns_forwarder">
            <td>5</td>
            <td><code>enable_dns_forwarder</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="LanProperties.enable">
            <td>6</td>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr></table>

### Lif {#Lif}


*Defined in [fuchsia.router.config/routercfg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/routercfg.fidl;l=40)*

<p>A logical interface (LIF) is an abstraction that represents an L3 interface
(hence, you can assign an IP address to it, for example).
The relationship between logical interfaces and ports are as follows:</p>
<ul>
<li>A LIF can be associated with either a single physical port,
multiple ports (bridge (SVI) or Link aggregation),
or with no port at all (GRE interface, e.g.).</li>
<li>A single port can be associated with multiple LIFs (802.1q tagged port).</li>
<li>A LIF can change associations from one port to another
(in the case of a port failure, e.g.)</li>
</ul>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Lif.element">
            <td>1</td>
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
        </tr><tr id="Lif.type">
            <td>2</td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#LifType'>LifType</a></code>
            </td>
            <td></td>
        </tr><tr id="Lif.name">
            <td>3</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="Lif.port_ids">
            <td>4</td>
            <td><code>port_ids</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td></td>
        </tr><tr id="Lif.vlan">
            <td>5</td>
            <td><code>vlan</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr><tr id="Lif.properties">
            <td>6</td>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#LifProperties'>LifProperties</a></code>
            </td>
            <td></td>
        </tr></table>

### Pppoe {#Pppoe}


*Defined in [fuchsia.router.config/wan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wan.fidl;l=41)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Pppoe.credentials">
            <td>1</td>
            <td><code>credentials</code></td>
            <td>
                <code><a class='link' href='#Credentials'>Credentials</a></code>
            </td>
            <td></td>
        </tr></table>

### Pptp {#Pptp}


*Defined in [fuchsia.router.config/wan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wan.fidl;l=45)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Pptp.credentials">
            <td>1</td>
            <td><code>credentials</code></td>
            <td>
                <code><a class='link' href='#Credentials'>Credentials</a></code>
            </td>
            <td></td>
        </tr><tr id="Pptp.server">
            <td>2</td>
            <td><code>server</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
        </tr></table>

### RoutingFeatures {#RoutingFeatures}


*Defined in [fuchsia.router.config/route.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/route.fidl;l=9)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RoutingFeatures.rip">
            <td>1</td>
            <td><code>rip</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="RoutingFeatures.ospf">
            <td>2</td>
            <td><code>ospf</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr></table>

### SecurityFeatures {#SecurityFeatures}


*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=13)*

<p>Security features define the features enabled or disabled on the router.
For example, NAT, firewall, passthough for common protocols that need it.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SecurityFeatures.PPTP_PASSTHRU">
            <td>1</td>
            <td><code>PPTP_PASSTHRU</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SecurityFeatures.L2TP_PASSTHRU">
            <td>2</td>
            <td><code>L2TP_PASSTHRU</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SecurityFeatures.IPSEC_PASSTHRU">
            <td>3</td>
            <td><code>IPSEC_PASSTHRU</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SecurityFeatures.RTSP_PASSTHRU">
            <td>4</td>
            <td><code>RTSP_PASSTHRU</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SecurityFeatures.H323_PASSTHRU">
            <td>5</td>
            <td><code>H323_PASSTHRU</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SecurityFeatures.SIP_PASSTHRU">
            <td>6</td>
            <td><code>SIP_PASSTHRU</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SecurityFeatures.ALLOW_MULTICAST">
            <td>7</td>
            <td><code>ALLOW_MULTICAST</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SecurityFeatures.NAT">
            <td>8</td>
            <td><code>NAT</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SecurityFeatures.FIREWALL">
            <td>9</td>
            <td><code>FIREWALL</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SecurityFeatures.V6_FIREWALL">
            <td>10</td>
            <td><code>V6_FIREWALL</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SecurityFeatures.UPNP">
            <td>11</td>
            <td><code>UPNP</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SecurityFeatures.DROP_ICMP_ECHO">
            <td>12</td>
            <td><code>DROP_ICMP_ECHO</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr></table>

### SystemAcl {#SystemAcl}


*Defined in [fuchsia.router.config/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=134)*

<p>SystemAcl describes an ACL installed at startup.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SystemAcl.element">
            <td>1</td>
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
        </tr><tr id="SystemAcl.selector">
            <td>2</td>
            <td><code>selector</code></td>
            <td>
                <code><a class='link' href='#FlowSelector'>FlowSelector</a></code>
            </td>
            <td></td>
        </tr><tr id="SystemAcl.ingress_port">
            <td>3</td>
            <td><code>ingress_port</code></td>
            <td>
                <code><a class='link' href='#port_number'>port_number</a></code>
            </td>
            <td></td>
        </tr><tr id="SystemAcl.egress_port">
            <td>4</td>
            <td><code>egress_port</code></td>
            <td>
                <code><a class='link' href='#port_number'>port_number</a></code>
            </td>
            <td></td>
        </tr><tr id="SystemAcl.acl_type">
            <td>5</td>
            <td><code>acl_type</code></td>
            <td>
                <code><a class='link' href='#AclType'>AclType</a></code>
            </td>
            <td></td>
        </tr><tr id="SystemAcl.acl_action">
            <td>6</td>
            <td><code>acl_action</code></td>
            <td>
                <code><a class='link' href='#AclAction'>AclAction</a></code>
            </td>
            <td></td>
        </tr></table>

### SystemConfig {#SystemConfig}


*Defined in [fuchsia.router.config/routercfg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/routercfg.fidl;l=75)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SystemConfig.element">
            <td>1</td>
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
        </tr><tr id="SystemConfig.timezone">
            <td>2</td>
            <td><code>timezone</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="SystemConfig.daylight_savings_time_enabled">
            <td>3</td>
            <td><code>daylight_savings_time_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SystemConfig.leds_enabled">
            <td>4</td>
            <td><code>leds_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="SystemConfig.hostname">
            <td>5</td>
            <td><code>hostname</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### Topology {#Topology}


*Defined in [fuchsia.router.config/routercfg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/routercfg.fidl;l=26)*

<p>Topology allows indicating which ports are part of a LAN interface and which ports are part of a WAN interface.
All ports part of a given LAN or WAN are bridged among themselves and an Switch Virtual Interface (SVI)
is created for cpu to get packets (our current bridge).
Typical consumer routers have two LIFs, a WAN and a LAN. These are L3 LIFs, with one port
associated to the WAN side and 1 or more ports (including the WIFI one) associated to the LAN.
The LAN ports are bridged together.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Topology.element">
            <td>1</td>
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
        </tr><tr id="Topology.lifs">
            <td>2</td>
            <td><code>lifs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Lif'>Lif</a>&gt;</code>
            </td>
            <td></td>
        </tr></table>

### WanProperties {#WanProperties}


*Defined in [fuchsia.router.config/wan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wan.fidl;l=64)*

<p>WanProperties holds the configuration associated to a WAN interface.
It holds the type of upstream connection and authentication credentials for that connection,
the mechanism to use to obtain an IP address and control of the interface state.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="WanProperties.connection_type">
            <td>1</td>
            <td><code>connection_type</code></td>
            <td>
                <code><a class='link' href='#WanConnection'>WanConnection</a></code>
            </td>
            <td></td>
        </tr><tr id="WanProperties.connection_parameters">
            <td>2</td>
            <td><code>connection_parameters</code></td>
            <td>
                <code><a class='link' href='#ConnectionParameters'>ConnectionParameters</a></code>
            </td>
            <td></td>
        </tr><tr id="WanProperties.address_method">
            <td>3</td>
            <td><code>address_method</code></td>
            <td>
                <code><a class='link' href='#WanAddressMethod'>WanAddressMethod</a></code>
            </td>
            <td></td>
        </tr><tr id="WanProperties.address_v4">
            <td>4</td>
            <td><code>address_v4</code></td>
            <td>
                <code><a class='link' href='#CidrAddress'>CidrAddress</a></code>
            </td>
            <td></td>
        </tr><tr id="WanProperties.gateway_v4">
            <td>5</td>
            <td><code>gateway_v4</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
        </tr><tr id="WanProperties.connection_v6_mode">
            <td>6</td>
            <td><code>connection_v6_mode</code></td>
            <td>
                <code><a class='link' href='#WanIpV6ConnectionMode'>WanIpV6ConnectionMode</a></code>
            </td>
            <td></td>
        </tr><tr id="WanProperties.address_v6">
            <td>7</td>
            <td><code>address_v6</code></td>
            <td>
                <code><a class='link' href='#CidrAddress'>CidrAddress</a></code>
            </td>
            <td></td>
        </tr><tr id="WanProperties.gateway_v6">
            <td>8</td>
            <td><code>gateway_v6</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td></td>
        </tr><tr id="WanProperties.hostname">
            <td>9</td>
            <td><code>hostname</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="WanProperties.clone_mac">
            <td>10</td>
            <td><code>clone_mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td></td>
        </tr><tr id="WanProperties.mtu">
            <td>11</td>
            <td><code>mtu</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="WanProperties.enable">
            <td>12</td>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="WanProperties.metric">
            <td>13</td>
            <td><code>metric</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### ChannelNumber {#ChannelNumber}
*Defined in [fuchsia.router.config/wireless.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wireless.fidl;l=20)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ChannelNumber.number">
            <td><code>number</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="ChannelNumber.auto_band">
            <td><code>auto_band</code></td>
            <td>
                <code><a class='link' href='#Band'>Band</a></code>
            </td>
            <td></td>
        </tr></table>

### ConnectionParameters {#ConnectionParameters}
*Defined in [fuchsia.router.config/wan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wan.fidl;l=55)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ConnectionParameters.pppoe">
            <td><code>pppoe</code></td>
            <td>
                <code><a class='link' href='#Pppoe'>Pppoe</a></code>
            </td>
            <td></td>
        </tr><tr id="ConnectionParameters.pptp">
            <td><code>pptp</code></td>
            <td>
                <code><a class='link' href='#Pptp'>Pptp</a></code>
            </td>
            <td></td>
        </tr><tr id="ConnectionParameters.l2tp">
            <td><code>l2tp</code></td>
            <td>
                <code><a class='link' href='#L2tp'>L2tp</a></code>
            </td>
            <td></td>
        </tr></table>

### Event {#Event}
*Defined in [fuchsia.router.config/event.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/event.fidl;l=10)*

<p>Event defines the events the Router Manager will generate based on configuration state changes.
The event contains only the object that has changed; for example, if a new forwarding rule
is added the event only contains that route, not the full routing table.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Event.deleted_element">
            <td><code>deleted_element</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.lif">
            <td><code>lif</code></td>
            <td>
                <code><a class='link' href='#Lif'>Lif</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.port">
            <td><code>port</code></td>
            <td>
                <code><a class='link' href='#Port'>Port</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.route">
            <td><code>route</code></td>
            <td>
                <code><a class='link' href='#Route'>Route</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.security_features">
            <td><code>security_features</code></td>
            <td>
                <code><a class='link' href='#SecurityFeatures'>SecurityFeatures</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.forwarding_rule">
            <td><code>forwarding_rule</code></td>
            <td>
                <code><a class='link' href='#PortForwardingRule'>PortForwardingRule</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.trigger_rule">
            <td><code>trigger_rule</code></td>
            <td>
                <code><a class='link' href='#PortTriggerRule'>PortTriggerRule</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.filter_rule">
            <td><code>filter_rule</code></td>
            <td>
                <code><a class='link' href='#FilterRule'>FilterRule</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.ipv6_pin_hole">
            <td><code>ipv6_pin_hole</code></td>
            <td>
                <code><a class='link' href='#Ipv6PinHoleRule'>Ipv6PinHoleRule</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.dhz_host">
            <td><code>dhz_host</code></td>
            <td>
                <code><a class='link' href='#DmzHost'>DmzHost</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.dhcp_options">
            <td><code>dhcp_options</code></td>
            <td>
                <code><a class='link' href='#DhcpServerOptions'>DhcpServerOptions</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.dhcp_reservation">
            <td><code>dhcp_reservation</code></td>
            <td>
                <code><a class='link' href='#DhcpReservation'>DhcpReservation</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.dns_resolver">
            <td><code>dns_resolver</code></td>
            <td>
                <code><a class='link' href='#DnsResolverConfig'>DnsResolverConfig</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.dns_forwarder">
            <td><code>dns_forwarder</code></td>
            <td>
                <code><a class='link' href='#DnsForwarder'>DnsForwarder</a></code>
            </td>
            <td></td>
        </tr><tr id="Event.system_config">
            <td><code>system_config</code></td>
            <td>
                <code><a class='link' href='#SystemConfig'>SystemConfig</a></code>
            </td>
            <td></td>
        </tr></table>

### LifProperties {#LifProperties}
*Defined in [fuchsia.router.config/routercfg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/routercfg.fidl;l=61)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LifProperties.wan">
            <td><code>wan</code></td>
            <td>
                <code><a class='link' href='#WanProperties'>WanProperties</a></code>
            </td>
            <td></td>
        </tr><tr id="LifProperties.lan">
            <td><code>lan</code></td>
            <td>
                <code><a class='link' href='#LanProperties'>LanProperties</a></code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### Band {#Band}
Type: <code>uint8</code>

*Defined in [fuchsia.router.config/wireless.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/wireless.fidl;l=15)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Band.BAND_2400_MHZ">
            <td>BAND_2400_MHZ</td>
            <td>1</td>
            <td></td>
        </tr><tr id="Band.BAND_5000_MHZ">
            <td>BAND_5000_MHZ</td>
            <td>2</td>
            <td></td>
        </tr></table>





## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="port_number">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.router.config/security.fidl;l=9">port_number</a></td>
            <td>
                <code>uint16</code></td>
            <td></td>
        </tr></table>

