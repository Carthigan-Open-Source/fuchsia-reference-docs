<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.wlanphyimpl



## **PROTOCOLS**

## WlanphyImpl {#WlanphyImpl}
*Defined in [fuchsia.hardware.wlanphyimpl/wlanphy-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanphyimpl/wlanphy-impl.fidl;l=46)*



### ClearCountry {#WlanphyImpl.ClearCountry}

<p>Set device to a world-safe country</p>


#### Request {#WlanphyImpl.ClearCountry_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#WlanphyImpl.ClearCountry_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### CreateIface {#WlanphyImpl.CreateIface}

<p>Create a new interface with the specified role, returning the interface id.
Some common error codes are:
ZX_ERR_NO_RESOURCES: maximum number of interfaces have already been created
ZX_ERR_NOT_SUPPORTED: device does not support the specified role</p>


#### Request {#WlanphyImpl.CreateIface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanphyImplCreateIfaceReq'>WlanphyImplCreateIfaceReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanphyImpl.CreateIface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### DestroyIface {#WlanphyImpl.DestroyIface}

<p>Destroy the interface with the matching id.</p>


#### Request {#WlanphyImpl.DestroyIface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#WlanphyImpl.DestroyIface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetCountry {#WlanphyImpl.GetCountry}

<p>Read currently configured country. Implementations are advised to read the
country directly from the firmware, where possible.</p>


#### Request {#WlanphyImpl.GetCountry_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#WlanphyImpl.GetCountry_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>country</code></td>
            <td>
                <code><a class='link' href='#WlanphyCountry'>WlanphyCountry</a></code>
            </td>
        </tr></table>

### Query {#WlanphyImpl.Query}

<p>Get information about the capabilities of the physical device.</p>


#### Request {#WlanphyImpl.Query_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#WlanphyImpl.Query_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#WlanphyImplInfo'>WlanphyImplInfo</a></code>
            </td>
        </tr></table>

### SetCountry {#WlanphyImpl.SetCountry}

<p>Set country with a WlanphyCountry</p>


#### Request {#WlanphyImpl.SetCountry_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>country</code></td>
            <td>
                <code><a class='link' href='#WlanphyCountry'>WlanphyCountry</a></code>
            </td>
        </tr></table>


#### Response {#WlanphyImpl.SetCountry_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### WlanphyImplCreateIfaceReq [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanphyImplCreateIfaceReq data-text="WlanphyImplCreateIfaceReq"}
*Defined in [fuchsia.hardware.wlanphyimpl/wlanphy-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanphyimpl/wlanphy-impl.fidl;l=11)*

<p>Parameters to create an interface.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanphyImplCreateIfaceReq.role">
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.wlaninfo/'>ddk.hw.wlan.wlaninfo</a>/<a class='link' href='../ddk.hw.wlan.wlaninfo/#WlanInfoMacRole'>WlanInfoMacRole</a></code>
            </td>
            <td><p>The station role for this interface. A device may support multiple roles,
but an interface is instantiated with a single role.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanphyImplCreateIfaceReq.mlme_channel">
            <td><code>mlme_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td><p>A handle to the direct MLME channel, if supported by the driver.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanphyImplCreateIfaceReq.has_init_mac_addr">
            <td><code>has_init_mac_addr</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether this iface creation request come with an initial MAC address.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanphyImplCreateIfaceReq.init_mac_addr">
            <td><code>init_mac_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The initial mac address set from configuration layer.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanphyImplInfo  {#WlanphyImplInfo data-text="WlanphyImplInfo"}
*Defined in [fuchsia.hardware.wlanphyimpl/wlanphy-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanphyimpl/wlanphy-impl.fidl;l=27)*

<p>Info about this WLAN PHY.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanphyImplInfo.supported_mac_roles">
            <td><code>supported_mac_roles</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.wlaninfo/'>ddk.hw.wlan.wlaninfo</a>/<a class='link' href='../ddk.hw.wlan.wlaninfo/#WlanInfoMacRole'>WlanInfoMacRole</a></code>
            </td>
            <td><p>Bitmask for MAC roles supported. For an interface, this will be a single
value.</p>

</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### WlanphyCountry [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#WlanphyCountry data-text="WlanphyCountry"}
*Defined in [fuchsia.hardware.wlanphyimpl/wlanphy-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanphyimpl/wlanphy-impl.fidl;l=36)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="WlanphyCountry.alpha2">
            <td><code>alpha2</code></td>
            <td>
                <code>uint8[2]</code>
            </td>
            <td><p>ISO Alpha-2 takes two octet alphabet characters.
This needs to be expanded if at least one WLAN device driver or firmware
requires more than two octets.</p>

</td>
        </tr><tr id="WlanphyCountry.val">
            <td><code>val</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="WLANPHY_ALPHA2_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanphyimpl/wlanphy-impl.fidl;l=33">WLANPHY_ALPHA2_LEN</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



