<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.internal





## **STRUCTS**

### BssConfig  {#BssConfig data-text="BssConfig"}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=36)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BssConfig.bssid">
            <td><code>bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BssConfig.bss_type">
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='#BssType'>BssType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BssConfig.remote">
            <td><code>remote</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BssDescription  {#BssDescription data-text="BssDescription"}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=91)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BssDescription.bssid">
            <td><code>bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BssDescription.bss_type">
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='#BssType'>BssType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BssDescription.beacon_period">
            <td><code>beacon_period</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BssDescription.timestamp">
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BssDescription.local_time">
            <td><code>local_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BssDescription.capability_info">
            <td><code>capability_info</code></td>
            <td>
                <code><a class='link' href='#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BssDescription.ies">
            <td><code>ies</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>All info elements present in the beacon or probe response frame.</p>

</td>
            <td>No default</td>
        </tr><tr id="BssDescription.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanChannel'>WlanChannel</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BssDescription.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BssDescription.snr_db">
            <td><code>snr_db</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ChannelSwitchInfo  {#ChannelSwitchInfo data-text="ChannelSwitchInfo"}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=148)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ChannelSwitchInfo.new_channel">
            <td><code>new_channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HtCapabilities  {#HtCapabilities data-text="HtCapabilities"}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=71)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HtCapabilities.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[26]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HtOperation  {#HtOperation data-text="HtOperation"}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=76)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HtOperation.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[22]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SignalReportIndication  {#SignalReportIndication data-text="SignalReportIndication"}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=140)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SignalReportIndication.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SignalReportIndication.snr_db">
            <td><code>snr_db</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### VhtCapabilities  {#VhtCapabilities data-text="VhtCapabilities"}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=81)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VhtCapabilities.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[12]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### VhtOperation  {#VhtOperation data-text="VhtOperation"}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=86)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VhtOperation.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[5]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WmmAcParams  {#WmmAcParams data-text="WmmAcParams"}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=123)*

<p>WFA WMM v1.2, 2.2.2</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WmmAcParams.ecw_min">
            <td><code>ecw_min</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Lower bound of contention window in exponential form
<code>cw_min = 2^(ecw_min) - 1</code>. The unit for contention window is &quot;slot time&quot;, which
is different for each standard (e.g. 9 microseconds, 13 microseconds, etc.)</p>

</td>
            <td>No default</td>
        </tr><tr id="WmmAcParams.ecw_max">
            <td><code>ecw_max</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Upper bound of contention window in exponential form
<code>cw_max = 2^(ecw_max) - 1</code>. The unit for contention window is &quot;slot time&quot;, which
is different for each standard (e.g. 9 microseconds, 13 microseconds, etc.)</p>

</td>
            <td>No default</td>
        </tr><tr id="WmmAcParams.aifsn">
            <td><code>aifsn</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Arbitration Interframe Spacing Number (control wait time between sending each frame)</p>

</td>
            <td>No default</td>
        </tr><tr id="WmmAcParams.txop_limit">
            <td><code>txop_limit</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>TXOP limit in unit of 32 microseconds</p>

</td>
            <td>No default</td>
        </tr><tr id="WmmAcParams.acm">
            <td><code>acm</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether admission control is mandatory</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WmmStatusResponse  {#WmmStatusResponse data-text="WmmStatusResponse"}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=114)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WmmStatusResponse.apsd">
            <td><code>apsd</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WmmStatusResponse.ac_be_params">
            <td><code>ac_be_params</code></td>
            <td>
                <code><a class='link' href='#WmmAcParams'>WmmAcParams</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WmmStatusResponse.ac_bk_params">
            <td><code>ac_bk_params</code></td>
            <td>
                <code><a class='link' href='#WmmAcParams'>WmmAcParams</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WmmStatusResponse.ac_vi_params">
            <td><code>ac_vi_params</code></td>
            <td>
                <code><a class='link' href='#WmmAcParams'>WmmAcParams</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WmmStatusResponse.ac_vo_params">
            <td><code>ac_vo_params</code></td>
            <td>
                <code><a class='link' href='#WmmAcParams'>WmmAcParams</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BssType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BssType}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=23)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BssType.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="BssType.INFRASTRUCTURE">
            <td><code>INFRASTRUCTURE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="BssType.INDEPENDENT">
            <td><code>INDEPENDENT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="BssType.MESH">
            <td><code>MESH</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="BssType.PERSONAL">
            <td><code>PERSONAL</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="BSS_TYPE_SELECTOR_ANY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=21">BSS_TYPE_SELECTOR_ANY</a></td>
            <td>
                    <code>15</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="BSS_TYPE_SELECTOR_INDEPENDENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=15">BSS_TYPE_SELECTOR_INDEPENDENT</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="BSS_TYPE_SELECTOR_INFRASTRUCTURE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=13">BSS_TYPE_SELECTOR_INFRASTRUCTURE</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="BSS_TYPE_SELECTOR_MESH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=17">BSS_TYPE_SELECTOR_MESH</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="BSS_TYPE_SELECTOR_PERSONAL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=19">BSS_TYPE_SELECTOR_PERSONAL</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="HT_CAP_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=47">HT_CAP_LEN</a></td>
            <td>
                    <code>26</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="HT_OP_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=51">HT_OP_LEN</a></td>
            <td>
                    <code>22</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="RATES_MAX_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=68">RATES_MAX_LEN</a></td>
            <td>
                    <code>22</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="VHT_CAP_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=55">VHT_CAP_LEN</a></td>
            <td>
                    <code>12</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="VHT_OP_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=59">VHT_OP_LEN</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BssTypeSelector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=11">BssTypeSelector</a></td>
            <td>
                <code>uint8</code></td>
            <td>
</td>
        </tr><tr id="CapabilityInfo">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=43">CapabilityInfo</a></td>
            <td>
                <code>uint16</code></td>
            <td>
</td>
        </tr></table>

