<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.wlan.common

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>



## **STRUCTS**

### BandRssiAdjustment  {#BandRssiAdjustment data-text="BandRssiAdjustment"}
*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=365)*
<p>An adjustment to be made to the observed RSSI values for BSSs in the specified band.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BandRssiAdjustment.band">
            <td><code>band</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#WlanBand'>WlanBand</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BandRssiAdjustment.rssi_adjustment">
            <td><code>rssi_adjustment</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BssDescription  {#BssDescription data-text="BssDescription"}
*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=280)*
<p>Type corresponding to a BSSDescription defined by IEEE Std 802.11-2020 6.3.3.3.2</p>
<p>This type only includes explicit fields for information frequently required
from a BSSDescription. All other fields are left in a raw buffer of IEs as
received in an advertisement from the AP, e.g., from a Beacon or Probe
Response frame.</p>
<p>The inclusion of a raw buffer of IEs ensures this type always includes all
the information an AP advertises, no matter the version of Fuchsia the
advertisement was received in.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BssDescription.bssid">
            <td><code>bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BssDescription.bss_type">
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='#BssType'>BssType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BssDescription.beacon_period">
            <td><code>beacon_period</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BssDescription.capability_info">
            <td><code>capability_info</code></td>
            <td>
                <code><a class='link' href='#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BssDescription.ies">
            <td><code>ies</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Buffer of IEs as received in an advertisement. E.g., from a Beacon
or Probe Response frame.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BssDescription.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#WlanChannel'>WlanChannel</a></code>
            </td>
            <td><p>Channel information for this BSS.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BssDescription.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>The running average of received signal strength indicator in units of dBm.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BssDescription.snr_db">
            <td><code>snr_db</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>The running average of snr in units of dB.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ScheduledScanPlan  {#ScheduledScanPlan data-text="ScheduledScanPlan"}
*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=333)*
<p>A scan plan defines the number of scan iterations and the interval between scans. Time of first
scan (e.g. t=0, t=interval, etc.) is determined by the firmware.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ScheduledScanPlan.interval">
            <td><code>interval</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The interval between scans, in seconds.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ScheduledScanPlan.iterations">
            <td><code>iterations</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of iterations to scan for. If 0, the scan plan will run indefinitely.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanChannel  {#WlanChannel data-text="WlanChannel"}
*Defined in [fuchsia.wlan.common/history.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/history.fidl;l=70)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 28</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanChannel.primary">
            <td><code>primary</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanChannel.cbw">
            <td><code>cbw</code></td>
            <td>
                <code><a class='link' href='#ChannelBandwidth'>ChannelBandwidth</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanChannel.secondary80">
            <td><code>secondary80</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanTxResult  {#WlanTxResult data-text="WlanTxResult"}
*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=159)*
<p>TX status reports are used by the Minstrel rate selection algorithm
Tests should use the default value in //src/connectivity/wlan/testing/hw-sim/src/lib.rs</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanTxResult.tx_result_entry">
            <td><code>tx_result_entry</code></td>
            <td>
                <code>array&lt;<a class='link' href='#WlanTxResultEntry'>WlanTxResultEntry</a>,&nbsp;8&gt;</code>
            </td>
            <td><p>up to 8 different tx_vector for one PPDU frame.
WLAN_TX_VECTOR_IDX_INVALID indicates no more entries.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanTxResult.peer_addr">
            <td><code>peer_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>Destination mac address, or addr1 in packet header.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanTxResult.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#WlanTxResultCode'>WlanTxResultCode</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanTxResultEntry  {#WlanTxResultEntry data-text="WlanTxResultEntry"}
*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=140)*
<p>One entry in a WlanTxResult report. Indicates a number of attempted transmissions on
a particular tx vector, but does not imply successful transmission.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanTxResultEntry.tx_vector_idx">
            <td><code>tx_vector_idx</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanTxResultEntry.attempts">
            <td><code>attempts</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Number of total attempts with this specific tx vector, including successful attempts.
DDK assumes the number of attempts per packet will not exceed 255. (typically &lt;= 8)</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanWmmAccessCategoryParameters  {#WlanWmmAccessCategoryParameters data-text="WlanWmmAccessCategoryParameters"}
*Defined in [fuchsia.wlan.common/associnfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/associnfo.fidl;l=27)*
<p>WFA WMM v1.2, 2.2.2</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanWmmAccessCategoryParameters.ecw_min">
            <td><code>ecw_min</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Lower bound of contention window in exponential form
<code>cw_min = 2^(ecw_min) - 1</code>. The unit for contention window is &quot;slot time&quot;, which
is different for each standard (e.g. 9 microseconds, 13 microseconds, etc.)</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmAccessCategoryParameters.ecw_max">
            <td><code>ecw_max</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Upper bound of contention window in exponential form
<code>cw_max = 2^(ecw_max) - 1</code>. The unit for contention window is &quot;slot time&quot;, which
is different for each standard (e.g. 9 microseconds, 13 microseconds, etc.)</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmAccessCategoryParameters.aifsn">
            <td><code>aifsn</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Arbitration Interframe Spacing Number (control wait time between sending each frame)</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmAccessCategoryParameters.txop_limit">
            <td><code>txop_limit</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>TXOP limit in unit of 32 microseconds</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmAccessCategoryParameters.acm">
            <td><code>acm</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether admission control is mandatory</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanWmmParameters  {#WlanWmmParameters data-text="WlanWmmParameters"}
*Defined in [fuchsia.wlan.common/associnfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/associnfo.fidl;l=17)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanWmmParameters.apsd">
            <td><code>apsd</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmParameters.ac_be_params">
            <td><code>ac_be_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmAccessCategoryParameters'>WlanWmmAccessCategoryParameters</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmParameters.ac_bk_params">
            <td><code>ac_bk_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmAccessCategoryParameters'>WlanWmmAccessCategoryParameters</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmParameters.ac_vi_params">
            <td><code>ac_vi_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmAccessCategoryParameters'>WlanWmmAccessCategoryParameters</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmParameters.ac_vo_params">
            <td><code>ac_vo_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmAccessCategoryParameters'>WlanWmmAccessCategoryParameters</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### BssType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BssType data-text="BssType"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=196)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BssType.UNKNOWN">
<td><h3 id="BssType.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="BssType.INFRASTRUCTURE">
<td><h3 id="BssType.INFRASTRUCTURE" class="add-link hide-from-toc">INFRASTRUCTURE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="BssType.INDEPENDENT">
<td><h3 id="BssType.INDEPENDENT" class="add-link hide-from-toc">INDEPENDENT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="BssType.MESH">
<td><h3 id="BssType.MESH" class="add-link hide-from-toc">MESH</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="BssType.PERSONAL">
<td><h3 id="BssType.PERSONAL" class="add-link hide-from-toc">PERSONAL</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### ChannelBandwidth [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ChannelBandwidth data-text="ChannelBandwidth"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/history.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/history.fidl;l=60)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 28</span>  <span class="fidl-attribute fidl-version">Added: 13</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ChannelBandwidth.CBW20">
<td><h3 id="ChannelBandwidth.CBW20" class="add-link hide-from-toc">CBW20</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ChannelBandwidth.CBW40">
<td><h3 id="ChannelBandwidth.CBW40" class="add-link hide-from-toc">CBW40</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ChannelBandwidth.CBW40BELOW">
<td><h3 id="ChannelBandwidth.CBW40BELOW" class="add-link hide-from-toc">CBW40BELOW</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ChannelBandwidth.CBW80">
<td><h3 id="ChannelBandwidth.CBW80" class="add-link hide-from-toc">CBW80</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="ChannelBandwidth.CBW160">
<td><h3 id="ChannelBandwidth.CBW160" class="add-link hide-from-toc">CBW160</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="ChannelBandwidth.CBW80P80">
<td><h3 id="ChannelBandwidth.CBW80P80" class="add-link hide-from-toc">CBW80P80</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
</table>

### DataPlaneType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DataPlaneType data-text="DataPlaneType"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=45)*
<p>Indicates where data plane is implemented.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DataPlaneType.ETHERNET_DEVICE">
<td><h3 id="DataPlaneType.ETHERNET_DEVICE" class="add-link hide-from-toc">ETHERNET_DEVICE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="DataPlaneType.GENERIC_NETWORK_DEVICE">
<td><h3 id="DataPlaneType.GENERIC_NETWORK_DEVICE" class="add-link hide-from-toc">GENERIC_NETWORK_DEVICE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### GuardInterval [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GuardInterval data-text="GuardInterval"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=111)*
<p>HT and VHT guard interval.
See IEEE 802.11-2016 Table 19-1 and Table 21-1.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GuardInterval.LONG_GI">
<td><h3 id="GuardInterval.LONG_GI" class="add-link hide-from-toc">LONG_GI</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="GuardInterval.SHORT_GI">
<td><h3 id="GuardInterval.SHORT_GI" class="add-link hide-from-toc">SHORT_GI</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### MacImplementationType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MacImplementationType data-text="MacImplementationType"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=59)*
<p>Indicates where MAC layer is implemented.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MacImplementationType.SOFTMAC">
<td><h3 id="MacImplementationType.SOFTMAC" class="add-link hide-from-toc">SOFTMAC</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="MacImplementationType.FULLMAC">
<td><h3 id="MacImplementationType.FULLMAC" class="add-link hide-from-toc">FULLMAC</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### PowerSaveType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PowerSaveType data-text="PowerSaveType"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=120)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PowerSaveType.PS_MODE_ULTRA_LOW_POWER">
<td><h3 id="PowerSaveType.PS_MODE_ULTRA_LOW_POWER" class="add-link hide-from-toc">PS_MODE_ULTRA_LOW_POWER</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="PowerSaveType.PS_MODE_LOW_POWER">
<td><h3 id="PowerSaveType.PS_MODE_LOW_POWER" class="add-link hide-from-toc">PS_MODE_LOW_POWER</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="PowerSaveType.PS_MODE_BALANCED">
<td><h3 id="PowerSaveType.PS_MODE_BALANCED" class="add-link hide-from-toc">PS_MODE_BALANCED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="PowerSaveType.PS_MODE_PERFORMANCE">
<td><h3 id="PowerSaveType.PS_MODE_PERFORMANCE" class="add-link hide-from-toc">PS_MODE_PERFORMANCE</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### ScanType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ScanType data-text="ScanType"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=103)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ScanType.ACTIVE">
<td><h3 id="ScanType.ACTIVE" class="add-link hide-from-toc">ACTIVE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ScanType.PASSIVE">
<td><h3 id="ScanType.PASSIVE" class="add-link hide-from-toc">PASSIVE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### WlanKeyType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanKeyType data-text="WlanKeyType"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.common/associnfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/associnfo.fidl;l=9)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanKeyType.PAIRWISE">
<td><h3 id="WlanKeyType.PAIRWISE" class="add-link hide-from-toc">PAIRWISE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WlanKeyType.GROUP">
<td><h3 id="WlanKeyType.GROUP" class="add-link hide-from-toc">GROUP</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="WlanKeyType.IGTK">
<td><h3 id="WlanKeyType.IGTK" class="add-link hide-from-toc">IGTK</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="WlanKeyType.PEER">
<td><h3 id="WlanKeyType.PEER" class="add-link hide-from-toc">PEER</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### WlanMacRole [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanMacRole data-text="WlanMacRole"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=86)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanMacRole.CLIENT">
<td><h3 id="WlanMacRole.CLIENT" class="add-link hide-from-toc">CLIENT</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WlanMacRole.AP">
<td><h3 id="WlanMacRole.AP" class="add-link hide-from-toc">AP</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="WlanMacRole.MESH">
<td><h3 id="WlanMacRole.MESH" class="add-link hide-from-toc">MESH</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### WlanPhyType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanPhyType data-text="WlanPhyType"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=19)*
<p>PHY types supporting different MCS and payload data rates.
Based off of dot11PHYType from IEEE 802.11-2016/2020 Annex C + Amendments</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanPhyType.DSSS">
<td><h3 id="WlanPhyType.DSSS" class="add-link hide-from-toc">DSSS</h3></td>
            <td><code>1</code></td>
            <td><p>IEEE 802.11-2016 Clause 15:
Direct Sequence Spread Spectrum
Supports 1, 2 Mbps.</p>
</td>
        </tr>
        <tr id="WlanPhyType.HR">
<td><h3 id="WlanPhyType.HR" class="add-link hide-from-toc">HR</h3></td>
            <td><code>2</code></td>
            <td><p>IEEE 802.11-2016 Clause 16:
High Rate DSSS
Supports 5.5, 11 Mbps.
Also referred to as ERP-CCK</p>
</td>
        </tr>
        <tr id="WlanPhyType.OFDM">
<td><h3 id="WlanPhyType.OFDM" class="add-link hide-from-toc">OFDM</h3></td>
            <td><code>3</code></td>
            <td><p>IEEE 802.11a/g or IEEE 802.11-2016 Clause 17:
Orthogonal Frequency Division Multiplexing
Supports 6, 9, 12, 18, 24, 36, 48, and 54 Mbps.</p>
</td>
        </tr>
        <tr id="WlanPhyType.ERP">
<td><h3 id="WlanPhyType.ERP" class="add-link hide-from-toc">ERP</h3></td>
            <td><code>4</code></td>
            <td><p>IEEE 802.11g or IEEE 802.11-2016 Clause 18:
Extended Rate PHY
Supports 1, 2, 5.5, 11, 12, 24 Mbps + optionally 6, 54 Mbps.
Encompasses DSSS/HR/OFDM rates and modulation.</p>
</td>
        </tr>
        <tr id="WlanPhyType.HT">
<td><h3 id="WlanPhyType.HT" class="add-link hide-from-toc">HT</h3></td>
            <td><code>5</code></td>
            <td><p>IEEE 802.11n or IEEE 802.11-2016 Clause 19:
High Throughput PHY
Supports rates up to 495 Mbps.</p>
</td>
        </tr>
        <tr id="WlanPhyType.DMG">
<td><h3 id="WlanPhyType.DMG" class="add-link hide-from-toc">DMG</h3></td>
            <td><code>6</code></td>
            <td><p>802.11ad or IEEE 802.11-2016 Clause 20:
Directional Multi-Gigabit PHY</p>
</td>
        </tr>
        <tr id="WlanPhyType.VHT">
<td><h3 id="WlanPhyType.VHT" class="add-link hide-from-toc">VHT</h3></td>
            <td><code>7</code></td>
            <td><p>IEEE 802.11ac or IEEE 802.11-2016 Clause 21:
Very High Throughput PHY
Supports rates up to 6.9 Gbps.</p>
</td>
        </tr>
        <tr id="WlanPhyType.TVHT">
<td><h3 id="WlanPhyType.TVHT" class="add-link hide-from-toc">TVHT</h3></td>
            <td><code>8</code></td>
            <td><p>IEEE 802.11af or IEEE 802.11-2016 Clause 22:
Television Very High Throughput PHY
Supports rates of up to 568.9 Mbps in TV spectrum</p>
</td>
        </tr>
        <tr id="WlanPhyType.S1G">
<td><h3 id="WlanPhyType.S1G" class="add-link hide-from-toc">S1G</h3></td>
            <td><code>9</code></td>
            <td><p>IEEE 802.11ah or IEEE 802.11-2020 Clause 23:
Sub 1-GHz PHY</p>
</td>
        </tr>
        <tr id="WlanPhyType.CDMG">
<td><h3 id="WlanPhyType.CDMG" class="add-link hide-from-toc">CDMG</h3></td>
            <td><code>10</code></td>
            <td><p>IEEE 802.11aj or IEEE 802.11-2020 Clause 24:
China Directional Multi-Gigabit PHY</p>
</td>
        </tr>
        <tr id="WlanPhyType.CMMG">
<td><h3 id="WlanPhyType.CMMG" class="add-link hide-from-toc">CMMG</h3></td>
            <td><code>11</code></td>
            <td><p>IEEE 802.11aj or IEEE 802.11-2020 Clause 25:
China Millimeter-wave Multi-Gigabit PHY</p>
</td>
        </tr>
        <tr id="WlanPhyType.HE">
<td><h3 id="WlanPhyType.HE" class="add-link hide-from-toc">HE</h3></td>
            <td><code>12</code></td>
            <td><p>IEEE 802.11ax: High Efficiency PHY
Supports rates of up to 9.6 Gbps (whew!)</p>
</td>
        </tr>
</table>

### WlanProtection [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanProtection data-text="WlanProtection"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=220)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanProtection.NONE">
<td><h3 id="WlanProtection.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="WlanProtection.RX">
<td><h3 id="WlanProtection.RX" class="add-link hide-from-toc">RX</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WlanProtection.TX">
<td><h3 id="WlanProtection.TX" class="add-link hide-from-toc">TX</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="WlanProtection.RX_TX">
<td><h3 id="WlanProtection.RX_TX" class="add-link hide-from-toc">RX_TX</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### WlanSoftmacHardwareCapabilityBit [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanSoftmacHardwareCapabilityBit data-text="WlanSoftmacHardwareCapabilityBit"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=169)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanSoftmacHardwareCapabilityBit.SHORT_PREAMBLE">
<td><h3 id="WlanSoftmacHardwareCapabilityBit.SHORT_PREAMBLE" class="add-link hide-from-toc">SHORT_PREAMBLE</h3></td>
            <td><code>32</code></td>
            <td><p>Short packet preamble.</p>
</td>
        </tr>
        <tr id="WlanSoftmacHardwareCapabilityBit.SPECTRUM_MGMT">
<td><h3 id="WlanSoftmacHardwareCapabilityBit.SPECTRUM_MGMT" class="add-link hide-from-toc">SPECTRUM_MGMT</h3></td>
            <td><code>256</code></td>
            <td><p>Spectrum management.</p>
</td>
        </tr>
        <tr id="WlanSoftmacHardwareCapabilityBit.QOS">
<td><h3 id="WlanSoftmacHardwareCapabilityBit.QOS" class="add-link hide-from-toc">QOS</h3></td>
            <td><code>512</code></td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacHardwareCapabilityBit.SHORT_SLOT_TIME">
<td><h3 id="WlanSoftmacHardwareCapabilityBit.SHORT_SLOT_TIME" class="add-link hide-from-toc">SHORT_SLOT_TIME</h3></td>
            <td><code>1024</code></td>
            <td><p>Short slot times after packet collision.</p>
</td>
        </tr>
        <tr id="WlanSoftmacHardwareCapabilityBit.RADIO_MSMT">
<td><h3 id="WlanSoftmacHardwareCapabilityBit.RADIO_MSMT" class="add-link hide-from-toc">RADIO_MSMT</h3></td>
            <td><code>4096</code></td>
            <td><p>Radio measurement.</p>
</td>
        </tr>
        <tr id="WlanSoftmacHardwareCapabilityBit.SIMULTANEOUS_CLIENT_AP">
<td><h3 id="WlanSoftmacHardwareCapabilityBit.SIMULTANEOUS_CLIENT_AP" class="add-link hide-from-toc">SIMULTANEOUS_CLIENT_AP</h3></td>
            <td><code>65536</code></td>
            <td></td>
        </tr>
</table>

### WlanTxResultCode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanTxResultCode data-text="WlanTxResultCode"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=149)*
<p>Outcome of a packet transmission.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanTxResultCode.FAILED">
<td><h3 id="WlanTxResultCode.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>0</code></td>
            <td><p>ACK was not received or transmission otherwise failed.</p>
</td>
        </tr>
        <tr id="WlanTxResultCode.SUCCESS">
<td><h3 id="WlanTxResultCode.SUCCESS" class="add-link hide-from-toc">SUCCESS</h3></td>
            <td><code>1</code></td>
            <td><p>ACK was received from peer.</p>
</td>
        </tr>
</table>


## **TABLES**

### ApfPacketFilterSupport  {#ApfPacketFilterSupport data-text="ApfPacketFilterSupport"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=147)*
<p>Android Packet Filter (APF) support.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ApfPacketFilterSupport.supported">
<td><h3 id="ApfPacketFilterSupport.supported" class="add-link hide-from-toc">1</h3></td>
            <td><code>supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="ApfPacketFilterSupport.version">
<td><h3 id="ApfPacketFilterSupport.version" class="add-link hide-from-toc">2</h3></td>
            <td><code>version</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Only valid if 'supported' is true.</p>
</td>
        </tr>
        <tr id="ApfPacketFilterSupport.max_filter_length">
<td><h3 id="ApfPacketFilterSupport.max_filter_length" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_filter_length</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Only valid if 'supported' is true.</p>
</td>
        </tr>
</table>

### DataPlaneExtension  {#DataPlaneExtension data-text="DataPlaneExtension"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=54)*
<p>Indicates where the data plane is implemented.
This is a MAC sublayer extension, usable for fullmac or softmac. This
extension is not part of the 802.11-2016 spec.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DataPlaneExtension.data_plane_type">
<td><h3 id="DataPlaneExtension.data_plane_type" class="add-link hide-from-toc">1</h3></td>
            <td><code>data_plane_type</code></td>
            <td>
                <code><a class='link' href='#DataPlaneType'>DataPlaneType</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DeviceExtension  {#DeviceExtension data-text="DeviceExtension"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=68)*
<p>Feature-like information specific to the device.
This is a MAC sublayer extension. This extension is not part of the
802.11-2016 spec.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceExtension.is_synthetic">
<td><h3 id="DeviceExtension.is_synthetic" class="add-link hide-from-toc">1</h3></td>
            <td><code>is_synthetic</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates that device is not a real hardware device. This extension only
exists to support the SYNTH value in
fuchsia.hardware.ethernet/EthernetFeature.</p>
</td>
        </tr>
        <tr id="DeviceExtension.mac_implementation_type">
<td><h3 id="DeviceExtension.mac_implementation_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>mac_implementation_type</code></td>
            <td>
                <code><a class='link' href='#MacImplementationType'>MacImplementationType</a></code>
            </td>
            <td><p>Indicates where MAC layer is implemented.</p>
</td>
        </tr>
        <tr id="DeviceExtension.tx_status_report_supported">
<td><h3 id="DeviceExtension.tx_status_report_supported" class="add-link hide-from-toc">3</h3></td>
            <td><code>tx_status_report_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether device supports transmission reports.</p>
</td>
        </tr>
</table>

### DfsFeature  {#DfsFeature data-text="DfsFeature"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=131)*
<p>Dynamic Frequency Selection.
See IEEE 802.11-2016 11.9.
This is a spectrum management feature, usable for fullmac or softmac.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DfsFeature.supported">
<td><h3 id="DfsFeature.supported" class="add-link hide-from-toc">1</h3></td>
            <td><code>supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, driver implements DFS procedures (e.g. vacate channel upon
detecting RADAR). Based on whether the driver implements DFS procedures,
higher layers may adjust their logic (e.g. to include/exclude channels
that require DFS).</p>
</td>
        </tr>
</table>

### DiscoverySupport  {#DiscoverySupport data-text="DiscoverySupport"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=31)*
<p>Features related to discovery of potential BSSs.
See IEEE 802.11-2016 11.1.4.2 and 11.1.4.3.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DiscoverySupport.scan_offload">
<td><h3 id="DiscoverySupport.scan_offload" class="add-link hide-from-toc">1</h3></td>
            <td><code>scan_offload</code></td>
            <td>
                <code><a class='link' href='#ScanOffloadExtension'>ScanOffloadExtension</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DiscoverySupport.probe_response_offload">
<td><h3 id="DiscoverySupport.probe_response_offload" class="add-link hide-from-toc">2</h3></td>
            <td><code>probe_response_offload</code></td>
            <td>
                <code><a class='link' href='#ProbeResponseOffloadExtension'>ProbeResponseOffloadExtension</a></code>
            </td>
            <td></td>
        </tr>
</table>

### JoinBssRequest  {#JoinBssRequest data-text="JoinBssRequest"}


*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=212)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="JoinBssRequest.bssid">
<td><h3 id="JoinBssRequest.bssid" class="add-link hide-from-toc">1</h3></td>
            <td><code>bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="JoinBssRequest.bss_type">
<td><h3 id="JoinBssRequest.bss_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='#BssType'>BssType</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="JoinBssRequest.remote">
<td><h3 id="JoinBssRequest.remote" class="add-link hide-from-toc">3</h3></td>
            <td><code>remote</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="JoinBssRequest.beacon_period">
<td><h3 id="JoinBssRequest.beacon_period" class="add-link hide-from-toc">4</h3></td>
            <td><code>beacon_period</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
</table>

### MacSublayerSupport  {#MacSublayerSupport data-text="MacSublayerSupport"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=82)*
<p>Features related to the MAC sublayer (below MLME).
See IEEE 802.11-2016 10.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MacSublayerSupport.rate_selection_offload">
<td><h3 id="MacSublayerSupport.rate_selection_offload" class="add-link hide-from-toc">1</h3></td>
            <td><code>rate_selection_offload</code></td>
            <td>
                <code><a class='link' href='#RateSelectionOffloadExtension'>RateSelectionOffloadExtension</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="MacSublayerSupport.data_plane">
<td><h3 id="MacSublayerSupport.data_plane" class="add-link hide-from-toc">2</h3></td>
            <td><code>data_plane</code></td>
            <td>
                <code><a class='link' href='#DataPlaneExtension'>DataPlaneExtension</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="MacSublayerSupport.device">
<td><h3 id="MacSublayerSupport.device" class="add-link hide-from-toc">3</h3></td>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#DeviceExtension'>DeviceExtension</a></code>
            </td>
            <td></td>
        </tr>
</table>

### MfpFeature  {#MfpFeature data-text="MfpFeature"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=107)*
<p>Management Frame Protection.
See IEEE 802.11-2016 4.5.4.9.
This is a security feature, usable for fullmac or softmac.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MfpFeature.supported">
<td><h3 id="MfpFeature.supported" class="add-link hide-from-toc">1</h3></td>
            <td><code>supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### OweFeature  {#OweFeature data-text="OweFeature"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=115)*
<p>Opportunistic Wireless Encryption.
See RFC 8110.
This is a security feature, usable for fullmac or softmac.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="OweFeature.supported">
<td><h3 id="OweFeature.supported" class="add-link hide-from-toc">1</h3></td>
            <td><code>supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### ProbeResponseOffloadExtension  {#ProbeResponseOffloadExtension data-text="ProbeResponseOffloadExtension"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=23)*
<p>Indicates where and how probe responses are to be handled.
See IEEE 802.11-2016 11.1.4.3.
This is a discovery extension, expected to be used for softmac only.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProbeResponseOffloadExtension.supported">
<td><h3 id="ProbeResponseOffloadExtension.supported" class="add-link hide-from-toc">1</h3></td>
            <td><code>supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, driver responds to probe requests; otherwise MLME must respond.</p>
</td>
        </tr>
</table>

### RateSelectionOffloadExtension  {#RateSelectionOffloadExtension data-text="RateSelectionOffloadExtension"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=39)*
<p>Indicates where and how rate selection logic is orchestrated.
See IEEE 802.11-2016 10.7.
This is a MAC sublayer extension, expected to be used for softmac only.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RateSelectionOffloadExtension.supported">
<td><h3 id="RateSelectionOffloadExtension.supported" class="add-link hide-from-toc">1</h3></td>
            <td><code>supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, driver orchestrates rate selection; otherwise MLME must do so.</p>
</td>
        </tr>
</table>

### SaeFeature  {#SaeFeature data-text="SaeFeature"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=91)*
<p>Simultaneous Authentication of Equals.
See IEEE 802.11-2016 12.4.
This is a security feature, usable for fullmac or softmac.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SaeFeature.driver_handler_supported">
<td><h3 id="SaeFeature.driver_handler_supported" class="add-link hide-from-toc">1</h3></td>
            <td><code>driver_handler_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>SAE can be handled by the driver.</p>
</td>
        </tr>
        <tr id="SaeFeature.sme_handler_supported">
<td><h3 id="SaeFeature.sme_handler_supported" class="add-link hide-from-toc">2</h3></td>
            <td><code>sme_handler_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>SAE can be handled by SME.</p>
</td>
        </tr>
        <tr id="SaeFeature.hash_to_element_supported">
<td><h3 id="SaeFeature.hash_to_element_supported" class="add-link hide-from-toc">3</h3></td>
            <td><code>hash_to_element_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether the driver is compatible with SAE hash-to-element.
In the SME handler case, this just means passing through SAE frames
with the SAE_HASH_TO_ELEMENT status code.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 30</span></div>
</td>
        </tr>
</table>

### ScanOffloadExtension  {#ScanOffloadExtension data-text="ScanOffloadExtension"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=11)*
<p>Indicates where and how scan logic is orchestrated.
See IEEE 802.11-2016 11.1.4.2 and 11.1.4.3.
This is a discovery extension, expected to be used for softmac only.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScanOffloadExtension.supported">
<td><h3 id="ScanOffloadExtension.supported" class="add-link hide-from-toc">1</h3></td>
            <td><code>supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, driver orchestrates scans; otherwise MLME must do so.</p>
</td>
        </tr>
        <tr id="ScanOffloadExtension.scan_cancel_supported">
<td><h3 id="ScanOffloadExtension.scan_cancel_supported" class="add-link hide-from-toc">2</h3></td>
            <td><code>scan_cancel_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 10</span></div>
</td>
        </tr>
</table>

### ScheduledScanMatchSet  {#ScheduledScanMatchSet data-text="ScheduledScanMatchSet"}


*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=347)*
<p>A nested set of attributes to match during scheduled scans. A BSS must meet ALL of the present
criteria in the match set to be considered a match.</p>
<p>Since not all hardware supports matching all types of attributes, there is no guarantee that the
reported BSSs are fully compliant with the match sets. A driver may return EINVAL if it cannot
support a match set, or may ignore the match criteria.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScheduledScanMatchSet.ssid">
<td><h3 id="ScheduledScanMatchSet.ssid" class="add-link hide-from-toc">1</h3></td>
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td><p>Optional.</p>
</td>
        </tr>
        <tr id="ScheduledScanMatchSet.bssid">
<td><h3 id="ScheduledScanMatchSet.bssid" class="add-link hide-from-toc">2</h3></td>
            <td><code>bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>Optional.</p>
</td>
        </tr>
        <tr id="ScheduledScanMatchSet.min_rssi_threshold">
<td><h3 id="ScheduledScanMatchSet.min_rssi_threshold" class="add-link hide-from-toc">3</h3></td>
            <td><code>min_rssi_threshold</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>Optional. Minimum RSSI threshold to be applied to all BSSs.</p>
</td>
        </tr>
        <tr id="ScheduledScanMatchSet.relative_rssi_threshold">
<td><h3 id="ScheduledScanMatchSet.relative_rssi_threshold" class="add-link hide-from-toc">4</h3></td>
            <td><code>relative_rssi_threshold</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>Optional. RSSI value delta, relative to the current connected BSS's RSSI to satisfy the
match set. May be negative (i.e. -5 dB would require an observed BSS's RSSI to be no less
than the current RSSI - 5 dB). If not currently connected, this field is ignored.</p>
</td>
        </tr>
        <tr id="ScheduledScanMatchSet.band_rssi_adjustments">
<td><h3 id="ScheduledScanMatchSet.band_rssi_adjustments" class="add-link hide-from-toc">5</h3></td>
            <td><code>band_rssi_adjustments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BandRssiAdjustment'>BandRssiAdjustment</a>&gt;</code>
            </td>
            <td><p>Optional. RSSI band adjustments to make to observed RSSI values before comparing to the
minimum and relative RSSI thresholds.</p>
</td>
        </tr>
</table>

### ScheduledScanRequest  {#ScheduledScanRequest data-text="ScheduledScanRequest"}


*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=301)*
<p>Request for scheduled scanning.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScheduledScanRequest.scan_plans">
<td><h3 id="ScheduledScanRequest.scan_plans" class="add-link hide-from-toc">1</h3></td>
            <td><code>scan_plans</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ScheduledScanPlan'>ScheduledScanPlan</a>&gt;</code>
            </td>
            <td><p>Required: one or more scan plans, to be run consecutively. In some firmware implementations,
the last scan plan may run indefinitely, regardless of the iterations field value.</p>
</td>
        </tr>
        <tr id="ScheduledScanRequest.ssids">
<td><h3 id="ScheduledScanRequest.ssids" class="add-link hide-from-toc">2</h3></td>
            <td><code>ssids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a>&gt;</code>
            </td>
            <td><p>Optional. Zero or more SSIDs to scan for.</p>
<p>If present, SSIDs should be included in probe requests.
If an empty string is present, a broadcast SSID should be sent in probe requests.
If the vector is empty or not present, only passive scanning should be performed.</p>
</td>
        </tr>
        <tr id="ScheduledScanRequest.frequencies">
<td><h3 id="ScheduledScanRequest.frequencies" class="add-link hide-from-toc">3</h3></td>
            <td><code>frequencies</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td><p>Optional. Zero or more channel frequencies that should be scanned. If empty or not present,
all channels for the regulatory domain will be scanned.</p>
</td>
        </tr>
        <tr id="ScheduledScanRequest.min_rssi_threshold">
<td><h3 id="ScheduledScanRequest.min_rssi_threshold" class="add-link hide-from-toc">4</h3></td>
            <td><code>min_rssi_threshold</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>Optional. Minimum RSSI threshold to be applied to all BSSs.</p>
</td>
        </tr>
        <tr id="ScheduledScanRequest.relative_rssi_threshold">
<td><h3 id="ScheduledScanRequest.relative_rssi_threshold" class="add-link hide-from-toc">5</h3></td>
            <td><code>relative_rssi_threshold</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>Optional. RSSI value delta, relative to the current connected BSS's RSSI to satisfy the
match set. May be negative (i.e. -5 dB would require an observed BSS's RSSI to be no less
than the current RSSI - 5 dB). If not currently connected, this field is ignored.</p>
</td>
        </tr>
        <tr id="ScheduledScanRequest.band_rssi_adjustments">
<td><h3 id="ScheduledScanRequest.band_rssi_adjustments" class="add-link hide-from-toc">6</h3></td>
            <td><code>band_rssi_adjustments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BandRssiAdjustment'>BandRssiAdjustment</a>&gt;</code>
            </td>
            <td><p>Optional. RSSI band adjustments to make to observed RSSI values before comparing to the
minimum and relative RSSI thresholds.</p>
</td>
        </tr>
        <tr id="ScheduledScanRequest.match_sets">
<td><h3 id="ScheduledScanRequest.match_sets" class="add-link hide-from-toc">7</h3></td>
            <td><code>match_sets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ScheduledScanMatchSet'>ScheduledScanMatchSet</a>&gt;</code>
            </td>
            <td><p>Zero or more sets of match criteria.</p>
<p>If present, only BSSs that pass through the top-level RSSI threshold filters AND match any
of the match sets will be reported.</p>
</td>
        </tr>
</table>

### SecuritySupport  {#SecuritySupport data-text="SecuritySupport"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=121)*
<p>Features related to security / access control and data confidentiality.
See IEEE 802.11-2016 4.5.4 and 802.11-2016 12.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecuritySupport.sae">
<td><h3 id="SecuritySupport.sae" class="add-link hide-from-toc">1</h3></td>
            <td><code>sae</code></td>
            <td>
                <code><a class='link' href='#SaeFeature'>SaeFeature</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecuritySupport.mfp">
<td><h3 id="SecuritySupport.mfp" class="add-link hide-from-toc">2</h3></td>
            <td><code>mfp</code></td>
            <td>
                <code><a class='link' href='#MfpFeature'>MfpFeature</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecuritySupport.owe">
<td><h3 id="SecuritySupport.owe" class="add-link hide-from-toc">3</h3></td>
            <td><code>owe</code></td>
            <td>
                <code><a class='link' href='#OweFeature'>OweFeature</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### SpectrumManagementSupport  {#SpectrumManagementSupport data-text="SpectrumManagementSupport"}


*Defined in [fuchsia.wlan.common/driver_features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/driver_features.fidl;l=141)*
<p>Features related to spectrum management.
See IEEE 802.11-2016 4.5.5, 11.8, and 11.9.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SpectrumManagementSupport.dfs">
<td><h3 id="SpectrumManagementSupport.dfs" class="add-link hide-from-toc">1</h3></td>
            <td><code>dfs</code></td>
            <td>
                <code><a class='link' href='#DfsFeature'>DfsFeature</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanKeyConfig  {#WlanKeyConfig data-text="WlanKeyConfig"}


*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=228)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanKeyConfig.protection">
<td><h3 id="WlanKeyConfig.protection" class="add-link hide-from-toc">1</h3></td>
            <td><code>protection</code></td>
            <td>
                <code><a class='link' href='#WlanProtection'>WlanProtection</a></code>
            </td>
            <td><p>Which path to protect: None, TX, RX, or TX and RX.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.cipher_oui">
<td><h3 id="WlanKeyConfig.cipher_oui" class="add-link hide-from-toc">2</h3></td>
            <td><code>cipher_oui</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;3&gt;</code>
            </td>
            <td><p>IEEE Cipher suite selector.
See IEEE Std 802.11-2016, 9.4.2.25.2, Table 9-131
Optional. If not specified, it's assumed that this is the IEEE OUI.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.cipher_type">
<td><h3 id="WlanKeyConfig.cipher_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>cipher_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#CipherSuiteType'>CipherSuiteType</a></code>
            </td>
            <td><p>The cipher type.
Required.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.key_type">
<td><h3 id="WlanKeyConfig.key_type" class="add-link hide-from-toc">4</h3></td>
            <td><code>key_type</code></td>
            <td>
                <code><a class='link' href='#WlanKeyType'>WlanKeyType</a></code>
            </td>
            <td><p>Whether this key is a pairwise, group or peer key.
Required.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.peer_addr">
<td><h3 id="WlanKeyConfig.peer_addr" class="add-link hide-from-toc">5</h3></td>
            <td><code>peer_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The peer MAC address for pairwise and peer keys.
For group keys this value is always the broadcast address.
Required.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.key_idx">
<td><h3 id="WlanKeyConfig.key_idx" class="add-link hide-from-toc">6</h3></td>
            <td><code>key_idx</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Index for rotating keys, e.g. group keys.
This value is always 0 for key types which aren't rotating, e.g. pairwise keys.
Required.</p>
<p>TODO(https://fxbug.dev/301104836): This is a uint8, but SetKeyDescriptor in MLME FIDL and
DeleteKeysDescriptor in Fullmac FIDL use a uint16 for key_id/key_idx. We should consider
making all these use the same type.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.key">
<td><h3 id="WlanKeyConfig.key" class="add-link hide-from-toc">7</h3></td>
            <td><code>key</code></td>
            <td>
                <code>vector&lt;uint8&gt;:32</code>
            </td>
            <td><p>They key's actual bytes.
Required.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.rsc">
<td><h3 id="WlanKeyConfig.rsc" class="add-link hide-from-toc">8</h3></td>
            <td><code>rsc</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Receive Sequence Counter for group keys only.
In all other cases the RSC will be 0.
Optional.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_BANDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=100">MAX_BANDS</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>This constant defined the fixed length for arrays containing the capabilities
for each band supported by a device driver.</p>
</td>
        </tr>
        <tr id="MAX_SUPPORTED_MAC_ROLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=95">MAX_SUPPORTED_MAC_ROLES</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>This constant defines fixed length for arrays containing MAC roles supported by
PHY entities.</p>
</td>
        </tr>
        <tr id="MAX_SUPPORTED_PHY_TYPES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=82">MAX_SUPPORTED_PHY_TYPES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>This constant defines fixed length for arrays containing PHY types supported by
PHY entities.</p>
</td>
        </tr>
        <tr id="WLAN_MAC_MAX_EXT_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/associnfo.fidl;l=55">WLAN_MAC_MAX_EXT_RATES</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>
</td>
        </tr>
        <tr id="WLAN_MAC_MAX_SUPP_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/associnfo.fidl;l=52">WLAN_MAC_MAX_SUPP_RATES</a></td>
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
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>
</td>
        </tr>
        <tr id="WLAN_TX_RESULT_MAX_ENTRY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=135">WLAN_TX_RESULT_MAX_ENTRY</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>
</td>
        </tr>
        <tr id="WLAN_TX_VECTOR_IDX_INVALID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=132">WLAN_TX_VECTOR_IDX_INVALID</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CapabilityInfo">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=267">CapabilityInfo</a></td>
            <td>
                <code>uint16</code></td>
            <td><p>Corresponds to the Capability Information field defined by IEEE Std 802.11-2020, 9.4.1.4.
This contains subfields that indicate support for requested or optional capabilities.</p>
<p>TODO(https://fxbug.dev/367315525) Consider making this a bitfield.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="WlanSoftmacHardwareCapability">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=193">WlanSoftmacHardwareCapability</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
</table>
