[TOC]

# fuchsia.net.name


## **PROTOCOLS**

## LookupAdmin {#LookupAdmin}
*Defined in [fuchsia.net.name/lookup_admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.name/lookup_admin.fidl#12)*

<p>Provides administration controls over name resolution settings.</p>

### SetDefaultDnsServers {#SetDefaultDnsServers}

<p>Sets the default DNS servers to <code>servers</code>.
+ request <code>servers</code> The list of servers to use for domain name resolution, in priority
order. An empty list means no default servers will be used. Only valid unicast addresses
will be accepted. Servers obtained at runtime via DHCP or NDP will be preferred over the
ones specified here.</p>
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
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a>&gt;[256]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#LookupAdmin_SetDefaultDnsServers_Result'>LookupAdmin_SetDefaultDnsServers_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### LookupAdmin_SetDefaultDnsServers_Response {#LookupAdmin_SetDefaultDnsServers_Response}
*Defined in [fuchsia.net.name/lookup_admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.name/lookup_admin.fidl#20)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### LookupAdmin_SetDefaultDnsServers_Result {#LookupAdmin_SetDefaultDnsServers_Result}
*Defined in [fuchsia.net.name/lookup_admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.name/lookup_admin.fidl#20)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LookupAdmin_SetDefaultDnsServers_Response'>LookupAdmin_SetDefaultDnsServers_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







