[TOC]

# fuchsia.wlan.device


## **PROTOCOLS**

## Connector {#Connector}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#120)*

<p>This protocol is used to connect to the real Phy protocol underlying this device.</p>

### Connect {#fuchsia.wlan.device/Connector.Connect}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Phy'>Phy</a>&gt;</code>
            </td>
        </tr></table>



## Phy {#Phy}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#107)*


### ClearCountry {#fuchsia.wlan.device/Phy.ClearCountry}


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
                <code>int32</code>
            </td>
        </tr></table>

### CreateIface {#fuchsia.wlan.device/Phy.CreateIface}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#CreateIfaceRequest'>CreateIfaceRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#CreateIfaceResponse'>CreateIfaceResponse</a></code>
            </td>
        </tr></table>

### DestroyIface {#fuchsia.wlan.device/Phy.DestroyIface}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#DestroyIfaceRequest'>DestroyIfaceRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#DestroyIfaceResponse'>DestroyIfaceResponse</a></code>
            </td>
        </tr></table>

### GetCountry {#fuchsia.wlan.device/Phy.GetCountry}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Phy_GetCountry_Result'>Phy_GetCountry_Result</a></code>
            </td>
        </tr></table>

### Query {#fuchsia.wlan.device/Phy.Query}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#QueryResponse'>QueryResponse</a></code>
            </td>
        </tr></table>

### SetCountry {#fuchsia.wlan.device/Phy.SetCountry}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#CountryCode'>CountryCode</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



## **STRUCTS**

### BandInfo {#BandInfo}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BandInfo.band_id">
            <td><code>band_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#Band'>Band</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BandInfo.ht_caps">
            <td><code>ht_caps</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BandInfo.vht_caps">
            <td><code>vht_caps</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BandInfo.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[12]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BandInfo.supported_channels">
            <td><code>supported_channels</code></td>
            <td>
                <code><a class='link' href='#ChannelList'>ChannelList</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ChannelList {#ChannelList}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#39)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ChannelList.base_freq">
            <td><code>base_freq</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ChannelList.channels">
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;uint8&gt;[200]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CountryCode {#CountryCode}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#103)*

<p>The country code for a target WLAN PHY device.
alpha2 is ISO 3166-1 code to indicate a country. eg. AF for Afghanistan.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CountryCode.alpha2">
            <td><code>alpha2</code></td>
            <td>
                <code>uint8[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CreateIfaceRequest {#CreateIfaceRequest}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#81)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateIfaceRequest.role">
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='#MacRole'>MacRole</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CreateIfaceRequest.sme_channel">
            <td><code>sme_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CreateIfaceRequest.init_mac_addr">
            <td><code>init_mac_addr</code></td>
            <td>
                <code>vector&lt;uint8&gt;[6]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CreateIfaceResponse {#CreateIfaceResponse}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#88)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateIfaceResponse.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CreateIfaceResponse.iface_id">
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DestroyIfaceRequest {#DestroyIfaceRequest}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#93)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DestroyIfaceRequest.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DestroyIfaceResponse {#DestroyIfaceResponse}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#97)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DestroyIfaceResponse.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PhyInfo {#PhyInfo}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#57)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PhyInfo.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PhyInfo.dev_path">
            <td><code>dev_path</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PhyInfo.hw_mac_address">
            <td><code>hw_mac_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PhyInfo.supported_phys">
            <td><code>supported_phys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedPhy'>SupportedPhy</a>&gt;[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PhyInfo.driver_features">
            <td><code>driver_features</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#DriverFeature'>DriverFeature</a>&gt;[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PhyInfo.mac_roles">
            <td><code>mac_roles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MacRole'>MacRole</a>&gt;[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PhyInfo.caps">
            <td><code>caps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Capability'>Capability</a>&gt;[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PhyInfo.bands">
            <td><code>bands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BandInfo'>BandInfo</a>&gt;[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Phy_GetCountry_Response {#Phy_GetCountry_Response}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#112)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Phy_GetCountry_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#CountryCode'>CountryCode</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### QueryResponse {#QueryResponse}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#76)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="QueryResponse.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="QueryResponse.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#PhyInfo'>PhyInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Capability {#Capability}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#26)*

<p>IEEE Std 802.11-206 Section 9.4.1.4 Capability Information Field</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Capability.SHORT_PREAMBLE">
            <td><code>SHORT_PREAMBLE</code></td>
            <td><code>32</code></td>
            <td></td>
        </tr><tr id="Capability.SPECTRUM_MGMT">
            <td><code>SPECTRUM_MGMT</code></td>
            <td><code>256</code></td>
            <td></td>
        </tr><tr id="Capability.QOS">
            <td><code>QOS</code></td>
            <td><code>512</code></td>
            <td></td>
        </tr><tr id="Capability.SHORT_SLOT_TIME">
            <td><code>SHORT_SLOT_TIME</code></td>
            <td><code>1024</code></td>
            <td></td>
        </tr><tr id="Capability.RADIO_MSMT">
            <td><code>RADIO_MSMT</code></td>
            <td><code>4096</code></td>
            <td></td>
        </tr><tr id="Capability.SIMULTANEOUS_CLIENT_AP">
            <td><code>SIMULTANEOUS_CLIENT_AP</code></td>
            <td><code>65536</code></td>
            <td></td>
        </tr></table>

### MacRole {#MacRole}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#19)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MacRole.CLIENT">
            <td><code>CLIENT</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="MacRole.AP">
            <td><code>AP</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="MacRole.MESH">
            <td><code>MESH</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### SupportedPhy {#SupportedPhy}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#11)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SupportedPhy.DSSS">
            <td><code>DSSS</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="SupportedPhy.CCK">
            <td><code>CCK</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="SupportedPhy.OFDM">
            <td><code>OFDM</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="SupportedPhy.HT">
            <td><code>HT</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="SupportedPhy.VHT">
            <td><code>VHT</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Phy_GetCountry_Result {#Phy_GetCountry_Result}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#112)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Phy_GetCountry_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Phy_GetCountry_Response'>Phy_GetCountry_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Phy_GetCountry_Result.err">
            <td><code>err</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NUM_RATES">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#45">MAX_NUM_RATES</a></td>
            <td>
                    <code>12</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



