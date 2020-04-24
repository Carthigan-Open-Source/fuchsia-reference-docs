[TOC]

# fuchsia.wlan.product.deprecatedconfiguration


## **PROTOCOLS**

## DeprecatedConfigurator {#DeprecatedConfigurator}
*Defined in [fuchsia.wlan.product.deprecatedconfiguration/wlan_deprecated_configuration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.product.deprecatedconfiguration/wlan_deprecated_configuration.fidl#12)*

<p>Allows for the configuration of WLAN devices to support legacy applications.</p>

### SetPreferredAccessPointMacAddress {#SetPreferredAccessPointMacAddress}

<p>Suggests a MAC address for <a class='link' href='../fuchsia.wlan.policy/'>fuchsia.wlan.policy</a>/<a class='link' href='../fuchsia.wlan.policy/#AccessPointProvider'>AccessPointProvider</a> to use when creating
new access point interfaces.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
        </tr></table>





## **STRUCTS**













