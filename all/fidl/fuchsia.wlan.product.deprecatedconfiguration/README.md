[TOC]

# fuchsia.wlan.product.deprecatedconfiguration


## **PROTOCOLS**

## DeprecatedConfigurator {#DeprecatedConfigurator}
*Defined in [fuchsia.wlan.product.deprecatedconfiguration/wlan_deprecated_configuration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.product.deprecatedconfiguration/wlan_deprecated_configuration.fidl#19)*

<p>Allows for the configuration of WLAN devices to support legacy applications.</p>

### SetPreferredAccessPointMacAddress {#fuchsia.wlan.product.deprecatedconfiguration/DeprecatedConfigurator.SetPreferredAccessPointMacAddress}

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



### SuggestAccessPointMacAddress {#fuchsia.wlan.product.deprecatedconfiguration/DeprecatedConfigurator.SuggestAccessPointMacAddress}

<p>Suggests a MAC address for <a class='link' href='../fuchsia.wlan.policy/'>fuchsia.wlan.policy</a>/<a class='link' href='../fuchsia.wlan.policy/#AccessPointProvider'>AccessPointProvider</a> to use when creating
new soft access point interfaces and notifies when the request is complete.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DeprecatedConfigurator_SuggestAccessPointMacAddress_Result'>DeprecatedConfigurator_SuggestAccessPointMacAddress_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DeprecatedConfigurator_SuggestAccessPointMacAddress_Response {#DeprecatedConfigurator_SuggestAccessPointMacAddress_Response}
*Defined in [fuchsia.wlan.product.deprecatedconfiguration/wlan_deprecated_configuration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.product.deprecatedconfiguration/wlan_deprecated_configuration.fidl#26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### SuggestMacAddressError {#SuggestMacAddressError}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.product.deprecatedconfiguration/wlan_deprecated_configuration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.product.deprecatedconfiguration/wlan_deprecated_configuration.fidl#11)*

<p>Represents error statuses returned by
<a class='link' href='#DeprecatedConfigurator.SuggestAccessPointMacAddress'>DeprecatedConfigurator.SuggestAccessPointMacAddress</a></p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>INVALID_ARGUMENTS</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### DeprecatedConfigurator_SuggestAccessPointMacAddress_Result {#DeprecatedConfigurator_SuggestAccessPointMacAddress_Result}
*Defined in [fuchsia.wlan.product.deprecatedconfiguration/wlan_deprecated_configuration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.product.deprecatedconfiguration/wlan_deprecated_configuration.fidl#26)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeprecatedConfigurator_SuggestAccessPointMacAddress_Response'>DeprecatedConfigurator_SuggestAccessPointMacAddress_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SuggestMacAddressError'>SuggestMacAddressError</a></code>
            </td>
            <td></td>
        </tr></table>







