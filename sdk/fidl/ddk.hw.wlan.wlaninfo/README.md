<link rel="stylesheet" href="../style.css" />

[TOC]

# ddk.hw.wlan.wlaninfo





## **STRUCTS**

### WlanInfoBandInfo  {#WlanInfoBandInfo data-text="WlanInfoBandInfo"}
*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=154)*

<p>Information about a particular WLAN band. Capabilities are grouped by band, by
de facto industry standard.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanInfoBandInfo.band">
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
            <td>
</td>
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
            <td>
</td>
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

### WlanInfoChannelList  {#WlanInfoChannelList data-text="WlanInfoChannelList"}
*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=140)*

<p>A list of channels in a band. Channels are numbered as in IEEE Std 802.11-2016,
17.3.8.4.2, where each channel is defined as:</p>
<p>(base_freq + 5 * n) MHz</p>
<p>where n is between 1 and 200 (inclusive). Here n represents the channel number.</p>
<p>Example:
Standard 2.4GHz channels:
base_freq = 2407 MHz
n = 1-14</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanInfoChannelList.base_freq">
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

### WlanInfoBand [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanInfoBand}
Type: <code>uint32</code>

*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=112)*

<p>This is a simplified expression of channel starting frequencies. Expand this
list as Fuchsia evolves.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanInfoBand.TWO_GHZ">
            <td><code>TWO_GHZ</code></td>
            <td><code>0</code></td>
            <td><p>Channel starting frequency: 2.407 GHz.</p>

</td>
        </tr><tr id="WlanInfoBand.FIVE_GHZ">
            <td><code>FIVE_GHZ</code></td>
            <td><code>1</code></td>
            <td><p>Channel starting frequency: 5.000 GHz.</p>

</td>
        </tr><tr id="WlanInfoBand.COUNT">
            <td><code>COUNT</code></td>
            <td><code>2</code></td>
            <td><p>The number of defined bands.</p>

</td>
        </tr></table>

### WlanInfoDriverFeature [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanInfoDriverFeature}
Type: <code>uint32</code>

*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=48)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanInfoDriverFeature.SCAN_OFFLOAD">
            <td><code>SCAN_OFFLOAD</code></td>
            <td><code>1</code></td>
            <td><p>Device or driver implements scanning.</p>

</td>
        </tr><tr id="WlanInfoDriverFeature.RATE_SELECTION">
            <td><code>RATE_SELECTION</code></td>
            <td><code>2</code></td>
            <td><p>Device or driver implements rate selection.</p>

</td>
        </tr><tr id="WlanInfoDriverFeature.SYNTH">
            <td><code>SYNTH</code></td>
            <td><code>4</code></td>
            <td><p>Device is not a physical device.</p>

</td>
        </tr><tr id="WlanInfoDriverFeature.TX_STATUS_REPORT">
            <td><code>TX_STATUS_REPORT</code></td>
            <td><code>8</code></td>
            <td><p>Driver supports transmission reports, and will use the
wlanmac_ifc.report_tx_status() callback to report the status of each queued
transmission.</p>

</td>
        </tr><tr id="WlanInfoDriverFeature.DFS">
            <td><code>DFS</code></td>
            <td><code>16</code></td>
            <td><p>Set this flag to indicate whether SME should trust this device or driver to
handle DFS channels correctly in an active scan (e.g. it makes sure DFS
channel is safe to transmit before doing so).</p>

</td>
        </tr><tr id="WlanInfoDriverFeature.PROBE_RESP_OFFLOAD">
            <td><code>PROBE_RESP_OFFLOAD</code></td>
            <td><code>32</code></td>
            <td><p>Driver responds to probe requests in hardware.</p>

</td>
        </tr><tr id="WlanInfoDriverFeature.SAE_SME_AUTH">
            <td><code>SAE_SME_AUTH</code></td>
            <td><code>64</code></td>
            <td><p>Driver supports running the SAE handshake in SME.</p>

</td>
        </tr><tr id="WlanInfoDriverFeature.SAE_DRIVER_AUTH">
            <td><code>SAE_DRIVER_AUTH</code></td>
            <td><code>128</code></td>
            <td><p>Driver implements the SAE handshake.</p>

</td>
        </tr><tr id="WlanInfoDriverFeature.MFP">
            <td><code>MFP</code></td>
            <td><code>256</code></td>
            <td><p>Driver supports management frame protection and IGTK installation.</p>

</td>
        </tr><tr id="WlanInfoDriverFeature.SEPARATE_DATA_PLANE">
            <td><code>SEPARATE_DATA_PLANE</code></td>
            <td><code>512</code></td>
            <td>
</td>
        </tr></table>

### WlanInfoHardwareCapability [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanInfoHardwareCapability}
Type: <code>uint32</code>

*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=87)*

<p>IEEE Std 802.11-206 Section 9.4.1.4 Capability Information Field</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanInfoHardwareCapability.SHORT_PREAMBLE">
            <td><code>SHORT_PREAMBLE</code></td>
            <td><code>32</code></td>
            <td><p>Short packet preamble.</p>

</td>
        </tr><tr id="WlanInfoHardwareCapability.SPECTRUM_MGMT">
            <td><code>SPECTRUM_MGMT</code></td>
            <td><code>256</code></td>
            <td><p>Spectrum management.</p>

</td>
        </tr><tr id="WlanInfoHardwareCapability.QOS">
            <td><code>QOS</code></td>
            <td><code>512</code></td>
            <td>
</td>
        </tr><tr id="WlanInfoHardwareCapability.SHORT_SLOT_TIME">
            <td><code>SHORT_SLOT_TIME</code></td>
            <td><code>1024</code></td>
            <td><p>Short slot times after packet collision.</p>

</td>
        </tr><tr id="WlanInfoHardwareCapability.RADIO_MSMT">
            <td><code>RADIO_MSMT</code></td>
            <td><code>4096</code></td>
            <td><p>Radio measurement.</p>

</td>
        </tr><tr id="WlanInfoHardwareCapability.SIMULTANEOUS_CLIENT_AP">
            <td><code>SIMULTANEOUS_CLIENT_AP</code></td>
            <td><code>65536</code></td>
            <td>
</td>
        </tr></table>

### WlanInfoMacRole [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanInfoMacRole}
Type: <code>uint8</code>

*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=9)*

<p>Role of a WLAN device.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanInfoMacRole.CLIENT">
            <td><code>CLIENT</code></td>
            <td><code>1</code></td>
            <td><p>Device operating as a non-AP station (i.e., a client of an AP).</p>

</td>
        </tr><tr id="WlanInfoMacRole.AP">
            <td><code>AP</code></td>
            <td><code>2</code></td>
            <td><p>Device operating as an access point.</p>

</td>
        </tr><tr id="WlanInfoMacRole.MESH">
            <td><code>MESH</code></td>
            <td><code>4</code></td>
            <td><p>Device operating as a mesh node.</p>

</td>
        </tr></table>

### WlanInfoPhyType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanInfoPhyType}
Type: <code>uint32</code>

*Defined in [ddk.hw.wlan.wlaninfo/wlaninfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=20)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanInfoPhyType.DSSS">
            <td><code>DSSS</code></td>
            <td><code>1</code></td>
            <td><p>IEEE 802.11 for 1, 2 Mbps.</p>

</td>
        </tr><tr id="WlanInfoPhyType.CCK">
            <td><code>CCK</code></td>
            <td><code>2</code></td>
            <td><p>IEEE 802.11 for 5.5, 11 Mbps. ERP-CCK.</p>

</td>
        </tr><tr id="WlanInfoPhyType.ERP">
            <td><code>ERP</code></td>
            <td><code>4</code></td>
            <td><p>IEEE 802.11g, 1, 2, 5,5, 11, 12, 24 Mbps + [6, 54] Mbps.</p>

</td>
        </tr><tr id="WlanInfoPhyType.HT">
            <td><code>HT</code></td>
            <td><code>8</code></td>
            <td><p>IEEE 802.11n.</p>

</td>
        </tr><tr id="WlanInfoPhyType.VHT">
            <td><code>VHT</code></td>
            <td><code>16</code></td>
            <td><p>IEEE 802.11ac.</p>

</td>
        </tr><tr id="WlanInfoPhyType.HEW">
            <td><code>HEW</code></td>
            <td><code>32</code></td>
            <td><p>IEEE 802.11ax.</p>

</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="WLAN_INFO_BAND_2GHZ">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=123">WLAN_INFO_BAND_2GHZ</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_INFO_BAND_5GHZ">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=124">WLAN_INFO_BAND_5GHZ</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_INFO_BAND_INFO_MAX_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=150">WLAN_INFO_BAND_INFO_MAX_RATES</a></td>
            <td>
                    <code>12</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of rates in WlanInfoBandInfo.</p>

</td>
        </tr>
    <tr id="WLAN_INFO_CHANNEL_LIST_MAX_CHANNELS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=127">WLAN_INFO_CHANNEL_LIST_MAX_CHANNELS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of supported channels in a WlanInfoChannelList.</p>

</td>
        </tr>
    <tr id="WLAN_INFO_MAX_BANDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=176">WLAN_INFO_MAX_BANDS</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of bands supported in a WlanInfo struct. For now this is 2
to keep the struct a small, fixed size.</p>

</td>
        </tr>
    <tr id="WLAN_INFO_PHY_TYPE_OFDM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.wlan.wlaninfo/wlaninfo.fidl;l=46">WLAN_INFO_PHY_TYPE_OFDM</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



