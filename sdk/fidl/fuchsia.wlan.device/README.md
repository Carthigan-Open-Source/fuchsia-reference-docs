[TOC]

# fuchsia.wlan.device


## **PROTOCOLS**

## Phy {#Phy}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#116)*


### Query {#Query}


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

### CreateIface {#CreateIface}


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

### DestroyIface {#DestroyIface}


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

### SetCountry {#SetCountry}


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

### GetCountry {#GetCountry}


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

### ClearCountry {#ClearCountry}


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

## Connector {#Connector}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#129)*

<p>This protocol is used to connect to the real Phy protocol underlying this device.</p>

### Connect {#Connect}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Phy'>Phy</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### Phy_GetCountry_Response {#Phy_GetCountry_Response}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#121)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#CountryCode'>CountryCode</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HtCapabilities {#HtCapabilities}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>ht_capability_info</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>ampdu_params</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>supported_mcs_set</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>ht_ext_capabilities</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>tx_beamforming_capabilities</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>asel_capabilities</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VhtCapabilities {#VhtCapabilities}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#43)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>vht_capability_info</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>supported_vht_mcs_and_nss_set</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ChannelList {#ChannelList}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#48)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>base_freq</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;uint8&gt;[200]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BandInfo {#BandInfo}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#58)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>band_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#Band'>Band</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>ht_caps</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.mlme/'>fuchsia.wlan.mlme</a>/<a class='link' href='../fuchsia.wlan.mlme/#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>vht_caps</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.mlme/'>fuchsia.wlan.mlme</a>/<a class='link' href='../fuchsia.wlan.mlme/#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[12]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>supported_channels</code></td>
            <td>
                <code><a class='link' href='#ChannelList'>ChannelList</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PhyInfo {#PhyInfo}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#66)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>dev_path</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>hw_mac_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>supported_phys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedPhy'>SupportedPhy</a>&gt;[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>driver_features</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#DriverFeature'>DriverFeature</a>&gt;[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>mac_roles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MacRole'>MacRole</a>&gt;[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>caps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Capability'>Capability</a>&gt;[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>bands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BandInfo'>BandInfo</a>&gt;[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### QueryResponse {#QueryResponse}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#85)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#PhyInfo'>PhyInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CreateIfaceRequest {#CreateIfaceRequest}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#90)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='#MacRole'>MacRole</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>sme_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>init_mac_addr</code></td>
            <td>
                <code>vector&lt;uint8&gt;[6]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CreateIfaceResponse {#CreateIfaceResponse}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#97)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DestroyIfaceRequest {#DestroyIfaceRequest}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#102)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DestroyIfaceResponse {#DestroyIfaceResponse}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#106)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CountryCode {#CountryCode}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#112)*

<p>The country code for a target WLAN PHY device.
alpha2 is ISO 3166-1 code to indicate a country. eg. AF for Afghanistan.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>alpha2</code></td>
            <td>
                <code>uint8[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### SupportedPhy {#SupportedPhy}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#11)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>DSSS</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>CCK</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>OFDM</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr>
            <td><code>HT</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr>
            <td><code>VHT</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr></table>

### MacRole {#MacRole}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#19)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>CLIENT</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>AP</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>MESH</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### Capability {#Capability}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#25)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>SHORT_PREAMBLE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>SPECTRUM_MGMT</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>SHORT_SLOT_TIME</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr>
            <td><code>RADIO_MSMT</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr>
            <td><code>SIMULTANEOUS_CLIENT_AP</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr>
            <td><code>QOS_CAPABLE</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Phy_GetCountry_Result {#Phy_GetCountry_Result}
*Defined in [fuchsia.wlan.device/phy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#121)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Phy_GetCountry_Response'>Phy_GetCountry_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NUM_RATES">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.device/phy.fidl#54">MAX_NUM_RATES</a></td>
            <td>
                    <code>12</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



