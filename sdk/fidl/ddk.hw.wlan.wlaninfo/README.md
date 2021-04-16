[TOC]

# ddk.hw.wlan.wlaninfo




## **STRUCTS**

### WlanInfoBandInfo {#WlanInfoBandInfo}
*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=150)*

<p>Information about a particular WLAN band. Capabilities are grouped by band, by
de facto industry standard.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanInfoBandInfo.band">
            <td><code>band</code></td>
            <td>
                <code><a class='link' href='#WlanInfoBand'>WlanInfoBand</a></code>
            </td>
            <td><p>The supported band.</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanInfoBandInfo.ht_supported">
            <td><code>ht_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>HT PHY capabilities, if supported.</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanInfoBandInfo.ht_caps">
            <td><code>ht_caps</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.ieee80211/'>ddk.hw.wlan.ieee80211</a>/<a class='link' href='../ddk.hw.wlan.ieee80211/#Ieee80211HtCapabilities'>Ieee80211HtCapabilities</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanInfoBandInfo.vht_supported">
            <td><code>vht_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>VHT PHY capabilities, if supported.</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanInfoBandInfo.vht_caps">
            <td><code>vht_caps</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.ieee80211/'>ddk.hw.wlan.ieee80211</a>/<a class='link' href='../ddk.hw.wlan.ieee80211/#Ieee80211VhtCapabilities'>Ieee80211VhtCapabilities</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanInfoBandInfo.rates">
            <td><code>rates</code></td>
            <td>
                <code>uint8[12]</code>
            </td>
            <td><p>Rates supported in this band, in units of 500 kbit/s (as defined in
IEEE Std 802.11-2016, 9.4.2.3). For example, 1 Mbit/s is represented as 0x02.</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanInfoBandInfo.supported_channels">
            <td><code>supported_channels</code></td>
            <td>
                <code><a class='link' href='#WlanInfoChannelList'>WlanInfoChannelList</a></code>
            </td>
            <td><p>Channels supported in this band.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanInfoChannelList {#WlanInfoChannelList}
*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=136)*

<p>A list of channels in a band. Channels are numbered as in IEEE Std 802.11-2016,
17.3.8.4.2, where each channel is defined as:</p>
<p>(base_freq + 5 * n) MHz</p>
<p>where n is between 1 and 200 (inclusive). Here n represents the channel number.</p>
<p>Example:
Standard 2.4GHz channels:
base_freq = 2407 MHz
n = 1-14</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanInfoChannelList.base_freq">
            <td><code>base_freq</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The base frequency in this band.</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanInfoChannelList.channels">
            <td><code>channels</code></td>
            <td>
                <code>uint8[64]</code>
            </td>
            <td><p>A list of channel center frequencies, as multiples of 5 MHz above base_freq.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### WlanInfoBand {#WlanInfoBand}
Type: <code>uint32</code>

*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=108)*

<p>This is a simplified expression of channel starting frequencies. Expand this
list as Fuchsia evolves.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanInfoBand.two_ghz">
            <td><code>two_ghz</code></td>
            <td><code>0</code></td>
            <td><p>Channel starting frequency: 2.407 GHz.</p>
</td>
        </tr><tr id="WlanInfoBand.five_ghz">
            <td><code>five_ghz</code></td>
            <td><code>1</code></td>
            <td><p>Channel starting frequency: 5.000 GHz.</p>
</td>
        </tr><tr id="WlanInfoBand.count">
            <td><code>count</code></td>
            <td><code>2</code></td>
            <td><p>The number of defined bands.</p>
</td>
        </tr></table>

### WlanInfoDriverFeature {#WlanInfoDriverFeature}
Type: <code>uint32</code>

*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=49)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanInfoDriverFeature.scan_offload">
            <td><code>scan_offload</code></td>
            <td><code>1</code></td>
            <td><p>Device or driver implements scanning.</p>
</td>
        </tr><tr id="WlanInfoDriverFeature.rate_selection">
            <td><code>rate_selection</code></td>
            <td><code>2</code></td>
            <td><p>Device or driver implements rate selection.</p>
</td>
        </tr><tr id="WlanInfoDriverFeature.synth">
            <td><code>synth</code></td>
            <td><code>4</code></td>
            <td><p>Device is not a physical device.</p>
</td>
        </tr><tr id="WlanInfoDriverFeature.tx_status_report">
            <td><code>tx_status_report</code></td>
            <td><code>8</code></td>
            <td><p>Driver supports transmission reports, and will use the
wlanmac_ifc.report_tx_status() callback to report the status of each queued
transmission.</p>
</td>
        </tr><tr id="WlanInfoDriverFeature.dfs">
            <td><code>dfs</code></td>
            <td><code>16</code></td>
            <td><p>Set this flag to indicate whether SME should trust this device or driver to
handle DFS channels correctly in an active scan (e.g. it makes sure DFS
channel is safe to transmit before doing so).</p>
</td>
        </tr><tr id="WlanInfoDriverFeature.probe_resp_offload">
            <td><code>probe_resp_offload</code></td>
            <td><code>32</code></td>
            <td><p>Driver responds to probe requests in hardware.</p>
</td>
        </tr><tr id="WlanInfoDriverFeature.sae_sme_auth">
            <td><code>sae_sme_auth</code></td>
            <td><code>64</code></td>
            <td><p>Driver supports running the SAE handshake in SME.</p>
</td>
        </tr><tr id="WlanInfoDriverFeature.sae_driver_auth">
            <td><code>sae_driver_auth</code></td>
            <td><code>128</code></td>
            <td><p>Driver implements the SAE handshake.</p>
</td>
        </tr><tr id="WlanInfoDriverFeature.mfp">
            <td><code>mfp</code></td>
            <td><code>256</code></td>
            <td><p>Driver supports management frame protection and IGTK installation.</p>
</td>
        </tr></table>

### WlanInfoHardwareCapability {#WlanInfoHardwareCapability}
Type: <code>uint32</code>

*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=83)*

<p>IEEE Std 802.11-206 Section 9.4.1.4 Capability Information Field</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanInfoHardwareCapability.short_preamble">
            <td><code>short_preamble</code></td>
            <td><code>32</code></td>
            <td><p>Short packet preamble.</p>
</td>
        </tr><tr id="WlanInfoHardwareCapability.spectrum_mgmt">
            <td><code>spectrum_mgmt</code></td>
            <td><code>256</code></td>
            <td><p>Spectrum management.</p>
</td>
        </tr><tr id="WlanInfoHardwareCapability.qos">
            <td><code>qos</code></td>
            <td><code>512</code></td>
            <td></td>
        </tr><tr id="WlanInfoHardwareCapability.short_slot_time">
            <td><code>short_slot_time</code></td>
            <td><code>1024</code></td>
            <td><p>Short slot times after packet collision.</p>
</td>
        </tr><tr id="WlanInfoHardwareCapability.radio_msmt">
            <td><code>radio_msmt</code></td>
            <td><code>4096</code></td>
            <td><p>Radio measurement.</p>
</td>
        </tr><tr id="WlanInfoHardwareCapability.simultaneous_client_ap">
            <td><code>simultaneous_client_ap</code></td>
            <td><code>65536</code></td>
            <td></td>
        </tr></table>

### WlanInfoMacRole {#WlanInfoMacRole}
Type: <code>uint8</code>

*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=10)*

<p>Role of a WLAN device.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanInfoMacRole.client">
            <td><code>client</code></td>
            <td><code>1</code></td>
            <td><p>Device operating as a non-AP station (i.e., a client of an AP).</p>
</td>
        </tr><tr id="WlanInfoMacRole.ap">
            <td><code>ap</code></td>
            <td><code>2</code></td>
            <td><p>Device operating as an access point.</p>
</td>
        </tr><tr id="WlanInfoMacRole.mesh">
            <td><code>mesh</code></td>
            <td><code>4</code></td>
            <td><p>Device operating as a mesh node.</p>
</td>
        </tr></table>

### WlanInfoPhyType {#WlanInfoPhyType}
Type: <code>uint32</code>

*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=21)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanInfoPhyType.dsss">
            <td><code>dsss</code></td>
            <td><code>1</code></td>
            <td><p>IEEE 802.11 for 1, 2 Mbps.</p>
</td>
        </tr><tr id="WlanInfoPhyType.cck">
            <td><code>cck</code></td>
            <td><code>2</code></td>
            <td><p>IEEE 802.11 for 5.5, 11 Mbps. ERP-CCK.</p>
</td>
        </tr><tr id="WlanInfoPhyType.erp">
            <td><code>erp</code></td>
            <td><code>4</code></td>
            <td><p>IEEE 802.11g, 1, 2, 5,5, 11, 12, 24 Mbps + [6, 54] Mbps.</p>
</td>
        </tr><tr id="WlanInfoPhyType.ht">
            <td><code>ht</code></td>
            <td><code>8</code></td>
            <td><p>IEEE 802.11n.</p>
</td>
        </tr><tr id="WlanInfoPhyType.vht">
            <td><code>vht</code></td>
            <td><code>16</code></td>
            <td><p>IEEE 802.11ac.</p>
</td>
        </tr><tr id="WlanInfoPhyType.hew">
            <td><code>hew</code></td>
            <td><code>32</code></td>
            <td><p>IEEE 802.11ax.</p>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="WLAN_INFO_BAND_2GHZ">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=119">WLAN_INFO_BAND_2GHZ</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_INFO_BAND_5GHZ">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=120">WLAN_INFO_BAND_5GHZ</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_INFO_BAND_INFO_MAX_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=146">WLAN_INFO_BAND_INFO_MAX_RATES</a></td>
            <td>
                    <code>12</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of rates in WlanInfoBandInfo.</p>
</td>
        </tr>
    <tr id="WLAN_INFO_CHANNEL_LIST_MAX_CHANNELS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=123">WLAN_INFO_CHANNEL_LIST_MAX_CHANNELS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of supported channels in a WlanInfoChannelList.</p>
</td>
        </tr>
    <tr id="WLAN_INFO_MAX_BANDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=172">WLAN_INFO_MAX_BANDS</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of bands supported in a WlanInfo struct. For now this is 2
to keep the struct a small, fixed size.</p>
</td>
        </tr>
    <tr id="WLAN_INFO_PHY_TYPE_OFDM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.banjo;l=47">WLAN_INFO_PHY_TYPE_OFDM</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



