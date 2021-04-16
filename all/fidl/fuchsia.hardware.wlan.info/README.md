[TOC]

# fuchsia.hardware.wlan.info




## **STRUCTS**

### WlanAssocCtx {#WlanAssocCtx}
*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=222)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanAssocCtx.bssid">
            <td><code>bssid</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.aid">
            <td><code>aid</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.listen_interval">
            <td><code>listen_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.phy">
            <td><code>phy</code></td>
            <td>
                <code><a class='link' href='#WlanPhyType'>WlanPhyType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.chan">
            <td><code>chan</code></td>
            <td>
                <code><a class='link' href='#WlanChannel'>WlanChannel</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.qos">
            <td><code>qos</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>QoS capable and parameters</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.wmm_params">
            <td><code>wmm_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmParams'>WlanWmmParams</a></code>
            </td>
            <td><p>WFA WMM v1.2, 2.2.2</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.rates_cnt">
            <td><code>rates_cnt</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Coincatenation of SupportedRates and ExtendedSupportedRates
IEEE Std 802.11-2016, 9.4.2.3 &amp; 9.4.2.13</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.rates">
            <td><code>rates</code></td>
            <td>
                <code>uint8[263]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.cap_info">
            <td><code>cap_info</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>IEEE Std 802.11-2016, 9.4.1.4</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.has_ht_cap">
            <td><code>has_ht_cap</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>IEEE Std 802.11-2016, 9.4.2.56, 57
Rx MCS Bitmask in Supported MCS Set field represents the set of MCS
the peer can receive at from this device, considering this device's Tx capability.</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.ieee80211/'>ddk.hw.wlan.ieee80211</a>/<a class='link' href='../ddk.hw.wlan.ieee80211/#Ieee80211HtCapabilities'>Ieee80211HtCapabilities</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.has_ht_op">
            <td><code>has_ht_op</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.ht_op">
            <td><code>ht_op</code></td>
            <td>
                <code><a class='link' href='#WlanHtOp'>WlanHtOp</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.has_vht_cap">
            <td><code>has_vht_cap</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>IEEE Std 802.11-2016, 9.4.2.158, 159</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.ieee80211/'>ddk.hw.wlan.ieee80211</a>/<a class='link' href='../ddk.hw.wlan.ieee80211/#Ieee80211VhtCapabilities'>Ieee80211VhtCapabilities</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.has_vht_op">
            <td><code>has_vht_op</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanAssocCtx.vht_op">
            <td><code>vht_op</code></td>
            <td>
                <code><a class='link' href='#WlanVhtOp'>WlanVhtOp</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanBssConfig {#WlanBssConfig}
*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=169)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanBssConfig.bssid">
            <td><code>bssid</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanBssConfig.bss_type">
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='#WlanBssType'>WlanBssType</a></code>
            </td>
            <td><p>Whether this BSS is an infrastructure or independent BSS.</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanBssConfig.remote">
            <td><code>remote</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If 'remote' is 'true', the BSS is <em>not</em> managed by this device.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanChannel {#WlanChannel}
*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=92)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanChannel.primary">
            <td><code>primary</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Channel index used for the primary channel</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanChannel.cbw">
            <td><code>cbw</code></td>
            <td>
                <code><a class='link' href='#WlanChannelBandwidth'>WlanChannelBandwidth</a></code>
            </td>
            <td><p>Channel Bandwidth</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanChannel.secondary80">
            <td><code>secondary80</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanHtOp {#WlanHtOp}
*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanHtOp.primary_chan">
            <td><code>primary_chan</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanHtOp.head">
            <td><code>head</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>First 8 bits of HT Operation:</p>
<ul>
<li>Secondary Channel Offset: 2 bits</li>
<li>STA Channel Width: 1 bit</li>
<li>RIFS Mode: 1 bit</li>
<li>Reserved: 4 bits</li>
<li>HT Protection: 2 bits</li>
<li>Nongreenfield HT STAs Present: 1 bit</li>
<li>Reserved: 1 bit</li>
<li>OBSS Non-HT STAs Present: 1 bit</li>
<li>Channel Center Frequency Segment 2: 8 bits (spec says &quot;11 bits&quot;: that can't be correct)</li>
<li>Reserved: 3 bits (spec says &quot;2 bits&quot;: can't be correct either)</li>
<li>Reserved: 6 bits</li>
<li>Dual Beacon: 1 bit</li>
<li>Dual CTS Protection: 1 bit</li>
</ul>
</td>
            <td>No default</td>
        </tr><tr id="WlanHtOp.tail">
            <td><code>tail</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Next 8 bits of HT Operation:</p>
<ul>
<li>STBC Beacon: 1 bit</li>
<li>L-SIG TXOP Protection Full Support: 1 bit</li>
<li>PCO Active: 1 bit</li>
<li>PCO Phase: 1 bit</li>
<li>Reserved: 4 bits</li>
</ul>
</td>
            <td>No default</td>
        </tr><tr id="WlanHtOp.rx_mcs_head">
            <td><code>rx_mcs_head</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanHtOp.rx_mcs_tail">
            <td><code>rx_mcs_tail</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanHtOp.tx_mcs">
            <td><code>tx_mcs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanSsid {#WlanSsid}
*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanSsid.len">
            <td><code>len</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanSsid.ssid">
            <td><code>ssid</code></td>
            <td>
                <code>uint8[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanVhtOp {#WlanVhtOp}
*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=58)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanVhtOp.vht_cbw">
            <td><code>vht_cbw</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanVhtOp.center_freq_seg0">
            <td><code>center_freq_seg0</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanVhtOp.center_freq_seg1">
            <td><code>center_freq_seg1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanVhtOp.basic_mcs">
            <td><code>basic_mcs</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanWmmAcParams {#WlanWmmAcParams}
*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=195)*

<p>WFA WMM v1.2, 2.2.2</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanWmmAcParams.ecw_min">
            <td><code>ecw_min</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Lower bound of contention window in exponential form
<code>cw_min = 2^(ecw_min) - 1</code>. The unit for contention window is &quot;slot time&quot;, which
is different for each standard (e.g. 9 microseconds, 13 microseconds, etc.)</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanWmmAcParams.ecw_max">
            <td><code>ecw_max</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Upper bound of contention window in exponential form
<code>cw_max = 2^(ecw_max) - 1</code>. The unit for contention window is &quot;slot time&quot;, which
is different for each standard (e.g. 9 microseconds, 13 microseconds, etc.)</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanWmmAcParams.aifsn">
            <td><code>aifsn</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Arbitration Interframe Spacing Number (control wait time between sending each frame)</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanWmmAcParams.txop_limit">
            <td><code>txop_limit</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>TXOP limit in unit of 32 microseconds</p>
</td>
            <td>No default</td>
        </tr><tr id="WlanWmmAcParams.acm">
            <td><code>acm</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether admission control is mandatory</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanWmmParams {#WlanWmmParams}
*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=186)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanWmmParams.apsd">
            <td><code>apsd</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanWmmParams.ac_be_params">
            <td><code>ac_be_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmAcParams'>WlanWmmAcParams</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanWmmParams.ac_bk_params">
            <td><code>ac_bk_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmAcParams'>WlanWmmAcParams</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanWmmParams.ac_vi_params">
            <td><code>ac_vi_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmAcParams'>WlanWmmAcParams</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WlanWmmParams.ac_vo_params">
            <td><code>ac_vo_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmAcParams'>WlanWmmAcParams</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### WlanAc {#WlanAc}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=179)*

<p>Access category
WFA WMM v1.2, 2.2.2 Table 6</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanAc.BACKGROUND">
            <td><code>BACKGROUND</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="WlanAc.BEST_EFFORT">
            <td><code>BEST_EFFORT</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="WlanAc.VIDEO">
            <td><code>VIDEO</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="WlanAc.VOICE">
            <td><code>VOICE</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>

### WlanBssType {#WlanBssType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=134)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanBssType.INFRASTRUCTURE">
            <td><code>INFRASTRUCTURE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="WlanBssType.IBSS">
            <td><code>IBSS</code></td>
            <td><code>2</code></td>
            <td><p>Independent BSS</p>
</td>
        </tr><tr id="WlanBssType.PERSONAL">
            <td><code>PERSONAL</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="WlanBssType.MESH">
            <td><code>MESH</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="WlanBssType.ANY_BSS">
            <td><code>ANY_BSS</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr></table>

### WlanChannelBandwidth {#WlanChannelBandwidth}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=67)*

<p>Channel Bandwidth. See IEEE 802.11-2016 21.2.4 Table 21-2
VHT notation</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanChannelBandwidth.B_20">
            <td><code>B_20</code></td>
            <td><code>0</code></td>
            <td><p>Default. Corresponds to SecondaryChannelOffset-None</p>
</td>
        </tr><tr id="WlanChannelBandwidth.B_40">
            <td><code>B_40</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="WlanChannelBandwidth.B_40BELOW">
            <td><code>B_40BELOW</code></td>
            <td><code>2</code></td>
            <td><p>Corresponds to SecondaryChannelOffset-Below</p>
</td>
        </tr><tr id="WlanChannelBandwidth.B_80">
            <td><code>B_80</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="WlanChannelBandwidth.B_160">
            <td><code>B_160</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="WlanChannelBandwidth.B_80P80">
            <td><code>B_80P80</code></td>
            <td><code>5</code></td>
            <td><p>Non-contiguous frequency segments</p>
</td>
        </tr></table>

### WlanGi {#WlanGi}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=113)*

<p>Guard Interval</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanGi.G_800NS">
            <td><code>G_800NS</code></td>
            <td><code>1</code></td>
            <td><p>all 802.11 phy</p>
</td>
        </tr><tr id="WlanGi.G_400NS">
            <td><code>G_400NS</code></td>
            <td><code>2</code></td>
            <td><p>802.11n/ac</p>
</td>
        </tr><tr id="WlanGi.G_200NS">
            <td><code>G_200NS</code></td>
            <td><code>4</code></td>
            <td><p>802.11n/ac</p>
</td>
        </tr><tr id="WlanGi.G_3200NS">
            <td><code>G_3200NS</code></td>
            <td><code>16</code></td>
            <td><p>802.11ax</p>
</td>
        </tr><tr id="WlanGi.G_1600NS">
            <td><code>G_1600NS</code></td>
            <td><code>32</code></td>
            <td><p>802.11ax</p>
</td>
        </tr></table>

### WlanKeyType {#WlanKeyType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=10)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanKeyType.PAIRWISE">
            <td><code>PAIRWISE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="WlanKeyType.GROUP">
            <td><code>GROUP</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="WlanKeyType.IGTK">
            <td><code>IGTK</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="WlanKeyType.PEER">
            <td><code>PEER</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>

### WlanPhyType {#WlanPhyType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=143)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanPhyType.DSSS">
            <td><code>DSSS</code></td>
            <td><code>1</code></td>
            <td><p>IEEE 802.11 for 1, 2 Mbps.</p>
</td>
        </tr><tr id="WlanPhyType.CCK">
            <td><code>CCK</code></td>
            <td><code>2</code></td>
            <td><p>IEEE 802.11 for 5.5, 11 Mbps. ERP-CCK.</p>
</td>
        </tr><tr id="WlanPhyType.ERP">
            <td><code>ERP</code></td>
            <td><code>4</code></td>
            <td><p>IEEE 802.11g, 1, 2, 5,5, 11, 12, 24 Mbps + [6, 54] Mbps.</p>
</td>
        </tr><tr id="WlanPhyType.HT">
            <td><code>HT</code></td>
            <td><code>8</code></td>
            <td><p>IEEE 802.11n.</p>
</td>
        </tr><tr id="WlanPhyType.VHT">
            <td><code>VHT</code></td>
            <td><code>16</code></td>
            <td><p>IEEE 802.11ac.</p>
</td>
        </tr><tr id="WlanPhyType.HEW">
            <td><code>HEW</code></td>
            <td><code>32</code></td>
            <td><p>IEEE 802.11ax.</p>
</td>
        </tr></table>

### WlanRxInfoValid {#WlanRxInfoValid}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.wlan.info/info.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=102)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanRxInfoValid.PHY">
            <td><code>PHY</code></td>
            <td><code>1</code></td>
            <td><p>Bits 6-31 reserved</p>
</td>
        </tr><tr id="WlanRxInfoValid.DATA_RATE">
            <td><code>DATA_RATE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="WlanRxInfoValid.CHAN_WIDTH">
            <td><code>CHAN_WIDTH</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="WlanRxInfoValid.MCS">
            <td><code>MCS</code></td>
            <td><code>8</code></td>
            <td></td>
        </tr><tr id="WlanRxInfoValid.RSSI">
            <td><code>RSSI</code></td>
            <td><code>16</code></td>
            <td></td>
        </tr><tr id="WlanRxInfoValid.SNR">
            <td><code>SNR</code></td>
            <td><code>32</code></td>
            <td></td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="WLAN_CHANNEL_BANDWIDTH__160">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=89">WLAN_CHANNEL_BANDWIDTH__160</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_CHANNEL_BANDWIDTH__20">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=84">WLAN_CHANNEL_BANDWIDTH__20</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_CHANNEL_BANDWIDTH__40">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=85">WLAN_CHANNEL_BANDWIDTH__40</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_CHANNEL_BANDWIDTH__40ABOVE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=86">WLAN_CHANNEL_BANDWIDTH__40ABOVE</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_CHANNEL_BANDWIDTH__40BELOW">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=87">WLAN_CHANNEL_BANDWIDTH__40BELOW</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_CHANNEL_BANDWIDTH__80">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=88">WLAN_CHANNEL_BANDWIDTH__80</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_CHANNEL_BANDWIDTH__80P80">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=90">WLAN_CHANNEL_BANDWIDTH__80P80</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_GI__1600NS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=132">WLAN_GI__1600NS</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_GI__200NS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=130">WLAN_GI__200NS</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_GI__3200NS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=131">WLAN_GI__3200NS</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_GI__400NS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=129">WLAN_GI__400NS</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_GI__800NS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=128">WLAN_GI__800NS</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_MAC_MAX_EXT_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=219">WLAN_MAC_MAX_EXT_RATES</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_MAC_MAX_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=220">WLAN_MAC_MAX_RATES</a></td>
            <td>
                    <code>263</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="WLAN_MAC_MAX_SUPP_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=218">WLAN_MAC_MAX_SUPP_RATES</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Information defined only within a context of association
Beware the subtle interpretation of each field: they are designed to
reflect the parameters safe to use within an association
Many parameters do not distinguish Rx capability from Tx capability.
In those cases, a capability is commonly applied to both Rx and Tx.
Some parameters are distinctively for Rx only, and some are Tx only.</p>
</td>
        </tr>
    <tr id="WLAN_PHY_TYPE_OFDM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.wlan.info/info.banjo;l=167">WLAN_PHY_TYPE_OFDM</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



