[TOC]

# fuchsia.wlan.product.deprecatedclient


## **PROTOCOLS**

## DeprecatedClient {#DeprecatedClient}
*Defined in [fuchsia.wlan.product.deprecatedclient/wlan_deprecated_client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.product.deprecatedclient/wlan_deprecated_client.fidl;l=33)*

<p>Allows legacy interactions with a WLAN client interface.</p>

### Status {#fuchsia.wlan.product.deprecatedclient/DeprecatedClient.Status}

<p>Queries the status of the most recently discovered WLAN client interface.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#WlanStatus'>WlanStatus</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Ap {#Ap}
*Defined in [fuchsia.wlan.product.deprecatedclient/wlan_deprecated_client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.product.deprecatedclient/wlan_deprecated_client.fidl;l=19)*

<p>Encapsulates information associated with the access point to which a WLAN client is associated.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ap.ssid">
            <td><code>ssid</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Ap.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanStatus {#WlanStatus}
*Defined in [fuchsia.wlan.product.deprecatedclient/wlan_deprecated_client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.product.deprecatedclient/wlan_deprecated_client.fidl;l=25)*

<p>Represents the current state of a WLAN client interface.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanStatus.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#State'>State</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanStatus.current_ap">
            <td><code>current_ap</code></td>
            <td>
                <code><a class='link' href='#Ap'>Ap</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### State {#State}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.product.deprecatedclient/wlan_deprecated_client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.product.deprecatedclient/wlan_deprecated_client.fidl;l=11)*

<p>Represents the current association state of a client interface if one exists.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="State.NO_CLIENT">
            <td><code>NO_CLIENT</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="State.DISASSOCIATED">
            <td><code>DISASSOCIATED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="State.ASSOCIATING">
            <td><code>ASSOCIATING</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="State.ASSOCIATED">
            <td><code>ASSOCIATED</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_SSID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.product.deprecatedclient/wlan_deprecated_client.fidl;l=8">MAX_SSID_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Maximum allowed SSID length</p>
</td>
        </tr>
    
</table>



