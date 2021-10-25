<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.device



## **PROTOCOLS**

## Connector {#Connector}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=139)*

<p>This protocol is used to connect to the real Phy protocol underlying this device.</p>


### Connect {#Connector.Connect}



#### Request {#Connector.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Phy'>Phy</a>&gt;</code>
            </td>
        </tr></table>



## Phy {#Phy}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=100)*



### ClearCountry {#Phy.ClearCountry}



#### Request {#Phy.ClearCountry_Request}
&lt;EMPTY&gt;


#### Response {#Phy.ClearCountry_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### CreateIface {#Phy.CreateIface}



#### Request {#Phy.CreateIface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#CreateIfaceRequest'>CreateIfaceRequest</a></code>
            </td>
        </tr></table>


#### Response {#Phy.CreateIface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#CreateIfaceResponse'>CreateIfaceResponse</a></code>
            </td>
        </tr></table>

### DestroyIface {#Phy.DestroyIface}



#### Request {#Phy.DestroyIface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#DestroyIfaceRequest'>DestroyIfaceRequest</a></code>
            </td>
        </tr></table>


#### Response {#Phy.DestroyIface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#DestroyIfaceResponse'>DestroyIfaceResponse</a></code>
            </td>
        </tr></table>

### GetCountry {#Phy.GetCountry}



#### Request {#Phy.GetCountry_Request}
&lt;EMPTY&gt;


#### Response {#Phy.GetCountry_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Phy_GetCountry_Result'>Phy_GetCountry_Result</a></code>
            </td>
        </tr></table>

### GetPsMode {#Phy.GetPsMode}



#### Request {#Phy.GetPsMode_Request}
&lt;EMPTY&gt;


#### Response {#Phy.GetPsMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Phy_GetPsMode_Result'>Phy_GetPsMode_Result</a></code>
            </td>
        </tr></table>

### Query {#Phy.Query}



#### Request {#Phy.Query_Request}
&lt;EMPTY&gt;


#### Response {#Phy.Query_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#QueryResponse'>QueryResponse</a></code>
            </td>
        </tr></table>

### SetCountry {#Phy.SetCountry}



#### Request {#Phy.SetCountry_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#CountryCode'>CountryCode</a></code>
            </td>
        </tr></table>


#### Response {#Phy.SetCountry_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### SetPsMode {#Phy.SetPsMode}



#### Request {#Phy.SetPsMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#PowerSaveType'>PowerSaveType</a></code>
            </td>
        </tr></table>


#### Response {#Phy.SetPsMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



## **STRUCTS**

### BandInfo  {#BandInfo data-text="BandInfo"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=50)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BandInfo.band_id">
            <td><code>band_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#Band'>Band</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandInfo.ht_caps">
            <td><code>ht_caps</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandInfo.vht_caps">
            <td><code>vht_caps</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandInfo.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[12]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandInfo.supported_channels">
            <td><code>supported_channels</code></td>
            <td>
                <code><a class='link' href='#ChannelList'>ChannelList</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ChannelList  {#ChannelList data-text="ChannelList"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=40)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ChannelList.base_freq">
            <td><code>base_freq</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ChannelList.channels">
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;uint8&gt;[200]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CountryCode  {#CountryCode data-text="CountryCode"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=96)*

<p>The country code for a target WLAN PHY device.
alpha2 is ISO 3166-1 code to indicate a country. eg. AF for Afghanistan.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CountryCode.alpha2">
            <td><code>alpha2</code></td>
            <td>
                <code>uint8[2]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateIfaceRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CreateIfaceRequest data-text="CreateIfaceRequest"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=74)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateIfaceRequest.role">
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='#MacRole'>MacRole</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateIfaceRequest.mlme_channel">
            <td><code>mlme_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateIfaceRequest.init_sta_addr">
            <td><code>init_sta_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateIfaceResponse  {#CreateIfaceResponse data-text="CreateIfaceResponse"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=81)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateIfaceResponse.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateIfaceResponse.iface_id">
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DestroyIfaceRequest  {#DestroyIfaceRequest data-text="DestroyIfaceRequest"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=86)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DestroyIfaceRequest.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DestroyIfaceResponse  {#DestroyIfaceResponse data-text="DestroyIfaceResponse"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=90)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DestroyIfaceResponse.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PhyInfo  {#PhyInfo data-text="PhyInfo"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=58)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PhyInfo.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PhyInfo.dev_path">
            <td><code>dev_path</code></td>
            <td>
                <code>string?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PhyInfo.supported_mac_roles">
            <td><code>supported_mac_roles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MacRole'>MacRole</a>&gt;[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Phy_GetCountry_Response  {#Phy_GetCountry_Response data-text="Phy_GetCountry_Response"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=119)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Phy_GetCountry_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#CountryCode'>CountryCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Phy_GetPsMode_Response  {#Phy_GetPsMode_Response data-text="Phy_GetPsMode_Response"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=130)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Phy_GetPsMode_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#PowerSaveType'>PowerSaveType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### QueryResponse  {#QueryResponse data-text="QueryResponse"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=69)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="QueryResponse.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="QueryResponse.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#PhyInfo'>PhyInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Capability [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Capability}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=26)*

<p>IEEE Std 802.11-206 Section 9.4.1.4 Capability Information Field</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Capability.SHORT_PREAMBLE">
            <td><code>SHORT_PREAMBLE</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="Capability.SPECTRUM_MGMT">
            <td><code>SPECTRUM_MGMT</code></td>
            <td><code>256</code></td>
            <td>
</td>
        </tr><tr id="Capability.QOS">
            <td><code>QOS</code></td>
            <td><code>512</code></td>
            <td>
</td>
        </tr><tr id="Capability.SHORT_SLOT_TIME">
            <td><code>SHORT_SLOT_TIME</code></td>
            <td><code>1024</code></td>
            <td>
</td>
        </tr><tr id="Capability.RADIO_MSMT">
            <td><code>RADIO_MSMT</code></td>
            <td><code>4096</code></td>
            <td>
</td>
        </tr><tr id="Capability.SIMULTANEOUS_CLIENT_AP">
            <td><code>SIMULTANEOUS_CLIENT_AP</code></td>
            <td><code>65536</code></td>
            <td>
</td>
        </tr></table>

### MacRole [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#MacRole}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=19)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MacRole.CLIENT">
            <td><code>CLIENT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="MacRole.AP">
            <td><code>AP</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="MacRole.MESH">
            <td><code>MESH</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### SupportedPhy [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SupportedPhy}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=11)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SupportedPhy.DSSS">
            <td><code>DSSS</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SupportedPhy.CCK">
            <td><code>CCK</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="SupportedPhy.OFDM">
            <td><code>OFDM</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="SupportedPhy.HT">
            <td><code>HT</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="SupportedPhy.VHT">
            <td><code>VHT</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### Phy_GetCountry_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Phy_GetCountry_Result data-text="Phy_GetCountry_Result"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=119)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Phy_GetCountry_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Phy_GetCountry_Response'>Phy_GetCountry_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Phy_GetCountry_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr></table>

### Phy_GetPsMode_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Phy_GetPsMode_Result data-text="Phy_GetPsMode_Result"}
*Defined in [fuchsia.wlan.device/phy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=130)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Phy_GetPsMode_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Phy_GetPsMode_Response'>Phy_GetPsMode_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Phy_GetPsMode_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NUM_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device/phy.fidl;l=46">MAX_NUM_RATES</a></td>
            <td>
                    <code>12</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



