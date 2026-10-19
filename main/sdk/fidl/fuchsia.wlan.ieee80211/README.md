<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.wlan.ieee80211

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>



## **STRUCTS**

### BssDescription  {#BssDescription data-text="BssDescription"}
*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=154)*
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
                <code><a class='link' href='#MacAddr'>MacAddr</a></code>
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
        <tr id="BssDescription.primary">
            <td><code>primary</code></td>
            <td>
                <code><a class='link' href='#ChannelNumber'>ChannelNumber</a></code>
            </td>
            <td><p>Channel information for this BSS.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BssDescription.bandwidth">
            <td><code>bandwidth</code></td>
            <td>
                <code><a class='link' href='#ChannelBandwidth'>ChannelBandwidth</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BssDescription.vht_secondary_80_channel">
            <td><code>vht_secondary_80_channel</code></td>
            <td>
                <code><a class='link' href='#ChannelNumber'>ChannelNumber</a></code>
            </td>
            <td></td>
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

### CSsid  {#CSsid data-text="CSsid"}
*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=10)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CSsid.len">
            <td><code>len</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="CSsid.data">
            <td><code>data</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;32&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ChannelNumber  {#ChannelNumber data-text="ChannelNumber"}
*Defined in [fuchsia.wlan.ieee80211/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/channel.fidl;l=36)*
<p>Channel information consisting of the frequency band and the channel number.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ChannelNumber.band">
            <td><code>band</code></td>
            <td>
                <code><a class='link' href='#WlanBand'>WlanBand</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ChannelNumber.number">
            <td><code>number</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HtCapabilities  {#HtCapabilities data-text="HtCapabilities"}
*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=36)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HtCapabilities.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;26&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HtOperation  {#HtOperation data-text="HtOperation"}
*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=41)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HtOperation.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;22&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VhtCapabilities  {#VhtCapabilities data-text="VhtCapabilities"}
*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=46)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="VhtCapabilities.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;12&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VhtOperation  {#VhtOperation data-text="VhtOperation"}
*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=51)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="VhtOperation.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;5&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanChannel  {#WlanChannel data-text="WlanChannel"}
*Defined in [fuchsia.wlan.ieee80211/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/channel.fidl;l=28)*
<p>Channel information derived from the DSSS parameter set, HT operation,
and VHT operation IEs, as well as the primary channel on which a frame
is received.</p>
<p>IEEE Std 802.11-2016, 9.4.2.4 - DSSS Parameter Set element
IEEE Std 802.11-2016, 9.4.2.57 - HT Operation element
IEEE Std 802.11-2016, 9.4.2.159 - VHT Operation element</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span>  <span class="fidl-attribute fidl-version">Added: 28</span></div>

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


## **ENUMS**

### BssType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BssType data-text="BssType"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=123)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>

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

*Defined in [fuchsia.wlan.ieee80211/channel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/channel.fidl;l=11)*
<p>Channel width is derived from the HT operation and VHT operation IEs,
or defaults to 20 MHz if not specified explicitly</p>
<p>IEEE Std 802.11-2016, Table 9-153 - HT/VHT Operation Information subfields</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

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

### CipherSuiteType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CipherSuiteType data-text="CipherSuiteType"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.ieee80211/rsn.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/rsn.fidl;l=8)*
<p>IEEE Std 802.11-2016, 9.4.2.25.2</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CipherSuiteType.USE_GROUP">
<td><h3 id="CipherSuiteType.USE_GROUP" class="add-link hide-from-toc">USE_GROUP</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.WEP_40">
<td><h3 id="CipherSuiteType.WEP_40" class="add-link hide-from-toc">WEP_40</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.TKIP">
<td><h3 id="CipherSuiteType.TKIP" class="add-link hide-from-toc">TKIP</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.RESERVED_3">
<td><h3 id="CipherSuiteType.RESERVED_3" class="add-link hide-from-toc">RESERVED_3</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.CCMP_128">
<td><h3 id="CipherSuiteType.CCMP_128" class="add-link hide-from-toc">CCMP_128</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.WEP_104">
<td><h3 id="CipherSuiteType.WEP_104" class="add-link hide-from-toc">WEP_104</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.BIP_CMAC_128">
<td><h3 id="CipherSuiteType.BIP_CMAC_128" class="add-link hide-from-toc">BIP_CMAC_128</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.GROUP_ADDRESSED_NOT_ALLOWED">
<td><h3 id="CipherSuiteType.GROUP_ADDRESSED_NOT_ALLOWED" class="add-link hide-from-toc">GROUP_ADDRESSED_NOT_ALLOWED</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.GCMP_128">
<td><h3 id="CipherSuiteType.GCMP_128" class="add-link hide-from-toc">GCMP_128</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.GCMP_256">
<td><h3 id="CipherSuiteType.GCMP_256" class="add-link hide-from-toc">GCMP_256</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.CCMP_256">
<td><h3 id="CipherSuiteType.CCMP_256" class="add-link hide-from-toc">CCMP_256</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.BIP_GMAC_128">
<td><h3 id="CipherSuiteType.BIP_GMAC_128" class="add-link hide-from-toc">BIP_GMAC_128</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.BIP_GMAC_256">
<td><h3 id="CipherSuiteType.BIP_GMAC_256" class="add-link hide-from-toc">BIP_GMAC_256</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.BIP_CMAC_256">
<td><h3 id="CipherSuiteType.BIP_CMAC_256" class="add-link hide-from-toc">BIP_CMAC_256</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="CipherSuiteType.RESERVED_14_TO_255">
<td><h3 id="CipherSuiteType.RESERVED_14_TO_255" class="add-link hide-from-toc">RESERVED_14_TO_255</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
</table>

### GuardInterval [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GuardInterval data-text="GuardInterval"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=238)*
<p>HT and VHT guard interval.
See IEEE 802.11-2016 Table 19-1 and Table 21-1.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>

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

### KeyType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#KeyType data-text="KeyType"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=83)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="KeyType.PAIRWISE">
<td><h3 id="KeyType.PAIRWISE" class="add-link hide-from-toc">PAIRWISE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="KeyType.GROUP">
<td><h3 id="KeyType.GROUP" class="add-link hide-from-toc">GROUP</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="KeyType.IGTK">
<td><h3 id="KeyType.IGTK" class="add-link hide-from-toc">IGTK</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="KeyType.PEER">
<td><h3 id="KeyType.PEER" class="add-link hide-from-toc">PEER</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### ReasonCode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ReasonCode data-text="ReasonCode"}
Type: <code>uint16</code>

*Defined in [fuchsia.wlan.ieee80211/reason_code.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/reason_code.fidl;l=8)*
<p>802.11 reason codes.  These values are common throughout the standard.
IEEE Std 802.11-2016, 9.4.1.7, Table 9-45</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ReasonCode.UNSPECIFIED_REASON">
<td><h3 id="ReasonCode.UNSPECIFIED_REASON" class="add-link hide-from-toc">UNSPECIFIED_REASON</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.INVALID_AUTHENTICATION">
<td><h3 id="ReasonCode.INVALID_AUTHENTICATION" class="add-link hide-from-toc">INVALID_AUTHENTICATION</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.LEAVING_NETWORK_DEAUTH">
<td><h3 id="ReasonCode.LEAVING_NETWORK_DEAUTH" class="add-link hide-from-toc">LEAVING_NETWORK_DEAUTH</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.REASON_INACTIVITY">
<td><h3 id="ReasonCode.REASON_INACTIVITY" class="add-link hide-from-toc">REASON_INACTIVITY</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.NO_MORE_STAS">
<td><h3 id="ReasonCode.NO_MORE_STAS" class="add-link hide-from-toc">NO_MORE_STAS</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.INVALID_CLASS2_FRAME">
<td><h3 id="ReasonCode.INVALID_CLASS2_FRAME" class="add-link hide-from-toc">INVALID_CLASS2_FRAME</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.INVALID_CLASS3_FRAME">
<td><h3 id="ReasonCode.INVALID_CLASS3_FRAME" class="add-link hide-from-toc">INVALID_CLASS3_FRAME</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.LEAVING_NETWORK_DISASSOC">
<td><h3 id="ReasonCode.LEAVING_NETWORK_DISASSOC" class="add-link hide-from-toc">LEAVING_NETWORK_DISASSOC</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.NOT_AUTHENTICATED">
<td><h3 id="ReasonCode.NOT_AUTHENTICATED" class="add-link hide-from-toc">NOT_AUTHENTICATED</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.UNACCEPTABLE_POWER_CAPABILITY">
<td><h3 id="ReasonCode.UNACCEPTABLE_POWER_CAPABILITY" class="add-link hide-from-toc">UNACCEPTABLE_POWER_CAPABILITY</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.UNACCEPTABLE_SUPPORTED_CHANNELS">
<td><h3 id="ReasonCode.UNACCEPTABLE_SUPPORTED_CHANNELS" class="add-link hide-from-toc">UNACCEPTABLE_SUPPORTED_CHANNELS</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.BSS_TRANSITION_DISASSOC">
<td><h3 id="ReasonCode.BSS_TRANSITION_DISASSOC" class="add-link hide-from-toc">BSS_TRANSITION_DISASSOC</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.REASON_INVALID_ELEMENT">
<td><h3 id="ReasonCode.REASON_INVALID_ELEMENT" class="add-link hide-from-toc">REASON_INVALID_ELEMENT</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MIC_FAILURE">
<td><h3 id="ReasonCode.MIC_FAILURE" class="add-link hide-from-toc">MIC_FAILURE</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.FOURWAY_HANDSHAKE_TIMEOUT">
<td><h3 id="ReasonCode.FOURWAY_HANDSHAKE_TIMEOUT" class="add-link hide-from-toc">FOURWAY_HANDSHAKE_TIMEOUT</h3></td>
            <td><code>15</code></td>
            <td><p>15 is named "4WAY_HANDSHAKE_TIMEOUT" in 802.11-2016.</p>
</td>
        </tr>
        <tr id="ReasonCode.GK_HANDSHAKE_TIMEOUT">
<td><h3 id="ReasonCode.GK_HANDSHAKE_TIMEOUT" class="add-link hide-from-toc">GK_HANDSHAKE_TIMEOUT</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.HANDSHAKE_ELEMENT_MISMATCH">
<td><h3 id="ReasonCode.HANDSHAKE_ELEMENT_MISMATCH" class="add-link hide-from-toc">HANDSHAKE_ELEMENT_MISMATCH</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.REASON_INVALID_GROUP_CIPHER">
<td><h3 id="ReasonCode.REASON_INVALID_GROUP_CIPHER" class="add-link hide-from-toc">REASON_INVALID_GROUP_CIPHER</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.REASON_INVALID_PAIRWISE_CIPHER">
<td><h3 id="ReasonCode.REASON_INVALID_PAIRWISE_CIPHER" class="add-link hide-from-toc">REASON_INVALID_PAIRWISE_CIPHER</h3></td>
            <td><code>19</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.REASON_INVALID_AKMP">
<td><h3 id="ReasonCode.REASON_INVALID_AKMP" class="add-link hide-from-toc">REASON_INVALID_AKMP</h3></td>
            <td><code>20</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.UNSUPPORTED_RSNE_VERSION">
<td><h3 id="ReasonCode.UNSUPPORTED_RSNE_VERSION" class="add-link hide-from-toc">UNSUPPORTED_RSNE_VERSION</h3></td>
            <td><code>21</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.INVALID_RSNE_CAPABILITIES">
<td><h3 id="ReasonCode.INVALID_RSNE_CAPABILITIES" class="add-link hide-from-toc">INVALID_RSNE_CAPABILITIES</h3></td>
            <td><code>22</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.IEEE802_1_X_AUTH_FAILED">
<td><h3 id="ReasonCode.IEEE802_1_X_AUTH_FAILED" class="add-link hide-from-toc">IEEE802_1_X_AUTH_FAILED</h3></td>
            <td><code>23</code></td>
            <td><p>23 is named "802_1_X_AUTH_FAILED" in 802.11-2016.</p>
</td>
        </tr>
        <tr id="ReasonCode.REASON_CIPHER_OUT_OF_POLICY">
<td><h3 id="ReasonCode.REASON_CIPHER_OUT_OF_POLICY" class="add-link hide-from-toc">REASON_CIPHER_OUT_OF_POLICY</h3></td>
            <td><code>24</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.TDLS_PEER_UNREACHABLE">
<td><h3 id="ReasonCode.TDLS_PEER_UNREACHABLE" class="add-link hide-from-toc">TDLS_PEER_UNREACHABLE</h3></td>
            <td><code>25</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.TDLS_UNSPECIFIED_REASON">
<td><h3 id="ReasonCode.TDLS_UNSPECIFIED_REASON" class="add-link hide-from-toc">TDLS_UNSPECIFIED_REASON</h3></td>
            <td><code>26</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.SSP_REQUESTED_DISASSOC">
<td><h3 id="ReasonCode.SSP_REQUESTED_DISASSOC" class="add-link hide-from-toc">SSP_REQUESTED_DISASSOC</h3></td>
            <td><code>27</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.NO_SSP_ROAMING_AGREEMENT">
<td><h3 id="ReasonCode.NO_SSP_ROAMING_AGREEMENT" class="add-link hide-from-toc">NO_SSP_ROAMING_AGREEMENT</h3></td>
            <td><code>28</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.BAD_CIPHER_OR_AKM">
<td><h3 id="ReasonCode.BAD_CIPHER_OR_AKM" class="add-link hide-from-toc">BAD_CIPHER_OR_AKM</h3></td>
            <td><code>29</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.NOT_AUTHORIZED_THIS_LOCATION">
<td><h3 id="ReasonCode.NOT_AUTHORIZED_THIS_LOCATION" class="add-link hide-from-toc">NOT_AUTHORIZED_THIS_LOCATION</h3></td>
            <td><code>30</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.SERVICE_CHANGE_PRECLUDES_TS">
<td><h3 id="ReasonCode.SERVICE_CHANGE_PRECLUDES_TS" class="add-link hide-from-toc">SERVICE_CHANGE_PRECLUDES_TS</h3></td>
            <td><code>31</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.UNSPECIFIED_QOS_REASON">
<td><h3 id="ReasonCode.UNSPECIFIED_QOS_REASON" class="add-link hide-from-toc">UNSPECIFIED_QOS_REASON</h3></td>
            <td><code>32</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.NOT_ENOUGH_BANDWIDTH">
<td><h3 id="ReasonCode.NOT_ENOUGH_BANDWIDTH" class="add-link hide-from-toc">NOT_ENOUGH_BANDWIDTH</h3></td>
            <td><code>33</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MISSING_ACKS">
<td><h3 id="ReasonCode.MISSING_ACKS" class="add-link hide-from-toc">MISSING_ACKS</h3></td>
            <td><code>34</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.EXCEEDED_TXOP">
<td><h3 id="ReasonCode.EXCEEDED_TXOP" class="add-link hide-from-toc">EXCEEDED_TXOP</h3></td>
            <td><code>35</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.STA_LEAVING">
<td><h3 id="ReasonCode.STA_LEAVING" class="add-link hide-from-toc">STA_LEAVING</h3></td>
            <td><code>36</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.END_TS_BA_DLS">
<td><h3 id="ReasonCode.END_TS_BA_DLS" class="add-link hide-from-toc">END_TS_BA_DLS</h3></td>
            <td><code>37</code></td>
            <td><p>37 is assigned to multiple names "END_TS", "END_BA", and "END_DLS" in 802.11-2016.</p>
</td>
        </tr>
        <tr id="ReasonCode.UNKNOWN_TS_BA">
<td><h3 id="ReasonCode.UNKNOWN_TS_BA" class="add-link hide-from-toc">UNKNOWN_TS_BA</h3></td>
            <td><code>38</code></td>
            <td><p>38 is assigned to multiple names "UNKNOWN_TS" and "UNKNOWN_BA" in 802.11-2016.</p>
</td>
        </tr>
        <tr id="ReasonCode.TIMEOUT">
<td><h3 id="ReasonCode.TIMEOUT" class="add-link hide-from-toc">TIMEOUT</h3></td>
            <td><code>39</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.PEERKEY_MISMATCH">
<td><h3 id="ReasonCode.PEERKEY_MISMATCH" class="add-link hide-from-toc">PEERKEY_MISMATCH</h3></td>
            <td><code>45</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.PEER_INITIATED">
<td><h3 id="ReasonCode.PEER_INITIATED" class="add-link hide-from-toc">PEER_INITIATED</h3></td>
            <td><code>46</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.AP_INITIATED">
<td><h3 id="ReasonCode.AP_INITIATED" class="add-link hide-from-toc">AP_INITIATED</h3></td>
            <td><code>47</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.REASON_INVALID_FT_ACTION_FRAME_COUNT">
<td><h3 id="ReasonCode.REASON_INVALID_FT_ACTION_FRAME_COUNT" class="add-link hide-from-toc">REASON_INVALID_FT_ACTION_FRAME_COUNT</h3></td>
            <td><code>48</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.REASON_INVALID_PMKID">
<td><h3 id="ReasonCode.REASON_INVALID_PMKID" class="add-link hide-from-toc">REASON_INVALID_PMKID</h3></td>
            <td><code>49</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.REASON_INVALID_MDE">
<td><h3 id="ReasonCode.REASON_INVALID_MDE" class="add-link hide-from-toc">REASON_INVALID_MDE</h3></td>
            <td><code>50</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.REASON_INVALID_FTE">
<td><h3 id="ReasonCode.REASON_INVALID_FTE" class="add-link hide-from-toc">REASON_INVALID_FTE</h3></td>
            <td><code>51</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_PEERING_CANCELED">
<td><h3 id="ReasonCode.MESH_PEERING_CANCELED" class="add-link hide-from-toc">MESH_PEERING_CANCELED</h3></td>
            <td><code>52</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_MAX_PEERS">
<td><h3 id="ReasonCode.MESH_MAX_PEERS" class="add-link hide-from-toc">MESH_MAX_PEERS</h3></td>
            <td><code>53</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_CONFIGURATION_POLICY_VIOLATION">
<td><h3 id="ReasonCode.MESH_CONFIGURATION_POLICY_VIOLATION" class="add-link hide-from-toc">MESH_CONFIGURATION_POLICY_VIOLATION</h3></td>
            <td><code>54</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_CLOSE_RCVD">
<td><h3 id="ReasonCode.MESH_CLOSE_RCVD" class="add-link hide-from-toc">MESH_CLOSE_RCVD</h3></td>
            <td><code>55</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_MAX_RETRIES">
<td><h3 id="ReasonCode.MESH_MAX_RETRIES" class="add-link hide-from-toc">MESH_MAX_RETRIES</h3></td>
            <td><code>56</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_CONFIRM_TIMEOUT">
<td><h3 id="ReasonCode.MESH_CONFIRM_TIMEOUT" class="add-link hide-from-toc">MESH_CONFIRM_TIMEOUT</h3></td>
            <td><code>57</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_INVALID_GTK">
<td><h3 id="ReasonCode.MESH_INVALID_GTK" class="add-link hide-from-toc">MESH_INVALID_GTK</h3></td>
            <td><code>58</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_INCONSISTENT_PARAMETERS">
<td><h3 id="ReasonCode.MESH_INCONSISTENT_PARAMETERS" class="add-link hide-from-toc">MESH_INCONSISTENT_PARAMETERS</h3></td>
            <td><code>59</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_INVALID_SECURITY_CAPABILITY">
<td><h3 id="ReasonCode.MESH_INVALID_SECURITY_CAPABILITY" class="add-link hide-from-toc">MESH_INVALID_SECURITY_CAPABILITY</h3></td>
            <td><code>60</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_PATH_ERROR_NO_PROXY_INFORMATION">
<td><h3 id="ReasonCode.MESH_PATH_ERROR_NO_PROXY_INFORMATION" class="add-link hide-from-toc">MESH_PATH_ERROR_NO_PROXY_INFORMATION</h3></td>
            <td><code>61</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_PATH_ERROR_NO_FORWARDING_INFORMATION">
<td><h3 id="ReasonCode.MESH_PATH_ERROR_NO_FORWARDING_INFORMATION" class="add-link hide-from-toc">MESH_PATH_ERROR_NO_FORWARDING_INFORMATION</h3></td>
            <td><code>62</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_PATH_ERROR_DESTINATION_UNREACHABLE">
<td><h3 id="ReasonCode.MESH_PATH_ERROR_DESTINATION_UNREACHABLE" class="add-link hide-from-toc">MESH_PATH_ERROR_DESTINATION_UNREACHABLE</h3></td>
            <td><code>63</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MAC_ADDRESS_ALREADY_EXISTS_IN_MBSS">
<td><h3 id="ReasonCode.MAC_ADDRESS_ALREADY_EXISTS_IN_MBSS" class="add-link hide-from-toc">MAC_ADDRESS_ALREADY_EXISTS_IN_MBSS</h3></td>
            <td><code>64</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_CHANNEL_SWITCH_REGULATORY_REQUIREMENTS">
<td><h3 id="ReasonCode.MESH_CHANNEL_SWITCH_REGULATORY_REQUIREMENTS" class="add-link hide-from-toc">MESH_CHANNEL_SWITCH_REGULATORY_REQUIREMENTS</h3></td>
            <td><code>65</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MESH_CHANNEL_SWITCH_UNSPECIFIED">
<td><h3 id="ReasonCode.MESH_CHANNEL_SWITCH_UNSPECIFIED" class="add-link hide-from-toc">MESH_CHANNEL_SWITCH_UNSPECIFIED</h3></td>
            <td><code>66</code></td>
            <td></td>
        </tr>
        <tr id="ReasonCode.MLME_LINK_FAILED">
<td><h3 id="ReasonCode.MLME_LINK_FAILED" class="add-link hide-from-toc">MLME_LINK_FAILED</h3></td>
            <td><code>128</code></td>
            <td><hr />
<h2>Values 67 to 127 are reserved by the IEEE protocol, and
values 128 to 65535 are reserved for platform use.</h2>
<p>MLME lost the link, usually caused by loss of signal with the AP.</p>
</td>
        </tr>
        <tr id="ReasonCode.FW_RX_STALLED">
<td><h3 id="ReasonCode.FW_RX_STALLED" class="add-link hide-from-toc">FW_RX_STALLED</h3></td>
            <td><code>129</code></td>
            <td><p>Driver detected a stalled Rx path in FW.</p>
</td>
        </tr>
        <tr id="ReasonCode.FW_HIGH_WME_RX_ERR_RATE">
<td><h3 id="ReasonCode.FW_HIGH_WME_RX_ERR_RATE" class="add-link hide-from-toc">FW_HIGH_WME_RX_ERR_RATE</h3></td>
            <td><code>130</code></td>
            <td><p>Driver detected high wme rx error rate in FW.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>
</td>
        </tr>
</table>

### StatusCode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StatusCode data-text="StatusCode"}
Type: <code>uint16</code>

*Defined in [fuchsia.wlan.ieee80211/status_code.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/status_code.fidl;l=8)*
<p>802.11 status codes.  These values are common throughout the standard.
IEEE Std 802.11-2016, 9.4.1.9, Table 9-46</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StatusCode.SUCCESS">
<td><h3 id="StatusCode.SUCCESS" class="add-link hide-from-toc">SUCCESS</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REFUSED_REASON_UNSPECIFIED">
<td><h3 id="StatusCode.REFUSED_REASON_UNSPECIFIED" class="add-link hide-from-toc">REFUSED_REASON_UNSPECIFIED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.TDLS_REJECTED_ALTERNATIVE_PROVIDED">
<td><h3 id="StatusCode.TDLS_REJECTED_ALTERNATIVE_PROVIDED" class="add-link hide-from-toc">TDLS_REJECTED_ALTERNATIVE_PROVIDED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.TDLS_REJECTED">
<td><h3 id="StatusCode.TDLS_REJECTED" class="add-link hide-from-toc">TDLS_REJECTED</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.SECURITY_DISABLED">
<td><h3 id="StatusCode.SECURITY_DISABLED" class="add-link hide-from-toc">SECURITY_DISABLED</h3></td>
            <td><code>5</code></td>
            <td><p>4 reserved.</p>
</td>
        </tr>
        <tr id="StatusCode.UNACCEPTABLE_LIFETIME">
<td><h3 id="StatusCode.UNACCEPTABLE_LIFETIME" class="add-link hide-from-toc">UNACCEPTABLE_LIFETIME</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.NOT_IN_SAME_BSS">
<td><h3 id="StatusCode.NOT_IN_SAME_BSS" class="add-link hide-from-toc">NOT_IN_SAME_BSS</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REFUSED_CAPABILITIES_MISMATCH">
<td><h3 id="StatusCode.REFUSED_CAPABILITIES_MISMATCH" class="add-link hide-from-toc">REFUSED_CAPABILITIES_MISMATCH</h3></td>
            <td><code>10</code></td>
            <td><p>8-9 reserved.</p>
</td>
        </tr>
        <tr id="StatusCode.DENIED_NO_ASSOCIATION_EXISTS">
<td><h3 id="StatusCode.DENIED_NO_ASSOCIATION_EXISTS" class="add-link hide-from-toc">DENIED_NO_ASSOCIATION_EXISTS</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_OTHER_REASON">
<td><h3 id="StatusCode.DENIED_OTHER_REASON" class="add-link hide-from-toc">DENIED_OTHER_REASON</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.UNSUPPORTED_AUTH_ALGORITHM">
<td><h3 id="StatusCode.UNSUPPORTED_AUTH_ALGORITHM" class="add-link hide-from-toc">UNSUPPORTED_AUTH_ALGORITHM</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.TRANSACTION_SEQUENCE_ERROR">
<td><h3 id="StatusCode.TRANSACTION_SEQUENCE_ERROR" class="add-link hide-from-toc">TRANSACTION_SEQUENCE_ERROR</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.CHALLENGE_FAILURE">
<td><h3 id="StatusCode.CHALLENGE_FAILURE" class="add-link hide-from-toc">CHALLENGE_FAILURE</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECTED_SEQUENCE_TIMEOUT">
<td><h3 id="StatusCode.REJECTED_SEQUENCE_TIMEOUT" class="add-link hide-from-toc">REJECTED_SEQUENCE_TIMEOUT</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_NO_MORE_STAS">
<td><h3 id="StatusCode.DENIED_NO_MORE_STAS" class="add-link hide-from-toc">DENIED_NO_MORE_STAS</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REFUSED_BASIC_RATES_MISMATCH">
<td><h3 id="StatusCode.REFUSED_BASIC_RATES_MISMATCH" class="add-link hide-from-toc">REFUSED_BASIC_RATES_MISMATCH</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_NO_SHORT_PREAMBLE_SUPPORT">
<td><h3 id="StatusCode.DENIED_NO_SHORT_PREAMBLE_SUPPORT" class="add-link hide-from-toc">DENIED_NO_SHORT_PREAMBLE_SUPPORT</h3></td>
            <td><code>19</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECTED_SPECTRUM_MANAGEMENT_REQUIRED">
<td><h3 id="StatusCode.REJECTED_SPECTRUM_MANAGEMENT_REQUIRED" class="add-link hide-from-toc">REJECTED_SPECTRUM_MANAGEMENT_REQUIRED</h3></td>
            <td><code>22</code></td>
            <td><p>20-21 reserved.</p>
</td>
        </tr>
        <tr id="StatusCode.REJECTED_BAD_POWER_CAPABILITY">
<td><h3 id="StatusCode.REJECTED_BAD_POWER_CAPABILITY" class="add-link hide-from-toc">REJECTED_BAD_POWER_CAPABILITY</h3></td>
            <td><code>23</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECTED_BAD_SUPPORTED_CHANNELS">
<td><h3 id="StatusCode.REJECTED_BAD_SUPPORTED_CHANNELS" class="add-link hide-from-toc">REJECTED_BAD_SUPPORTED_CHANNELS</h3></td>
            <td><code>24</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_NO_SHORT_SLOT_TIME_SUPPORT">
<td><h3 id="StatusCode.DENIED_NO_SHORT_SLOT_TIME_SUPPORT" class="add-link hide-from-toc">DENIED_NO_SHORT_SLOT_TIME_SUPPORT</h3></td>
            <td><code>25</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_NO_HT_SUPPORT">
<td><h3 id="StatusCode.DENIED_NO_HT_SUPPORT" class="add-link hide-from-toc">DENIED_NO_HT_SUPPORT</h3></td>
            <td><code>27</code></td>
            <td><p>26 reserved.</p>
</td>
        </tr>
        <tr id="StatusCode.R0KH_UNREACHABLE">
<td><h3 id="StatusCode.R0KH_UNREACHABLE" class="add-link hide-from-toc">R0KH_UNREACHABLE</h3></td>
            <td><code>28</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_PCO_TIME_NOT_SUPPORTED">
<td><h3 id="StatusCode.DENIED_PCO_TIME_NOT_SUPPORTED" class="add-link hide-from-toc">DENIED_PCO_TIME_NOT_SUPPORTED</h3></td>
            <td><code>29</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REFUSED_TEMPORARILY">
<td><h3 id="StatusCode.REFUSED_TEMPORARILY" class="add-link hide-from-toc">REFUSED_TEMPORARILY</h3></td>
            <td><code>30</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.ROBUST_MANAGEMENT_POLICY_VIOLATION">
<td><h3 id="StatusCode.ROBUST_MANAGEMENT_POLICY_VIOLATION" class="add-link hide-from-toc">ROBUST_MANAGEMENT_POLICY_VIOLATION</h3></td>
            <td><code>31</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.UNSPECIFIED_QOS_FAILURE">
<td><h3 id="StatusCode.UNSPECIFIED_QOS_FAILURE" class="add-link hide-from-toc">UNSPECIFIED_QOS_FAILURE</h3></td>
            <td><code>32</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_INSUFFICIENT_BANDWIDTH">
<td><h3 id="StatusCode.DENIED_INSUFFICIENT_BANDWIDTH" class="add-link hide-from-toc">DENIED_INSUFFICIENT_BANDWIDTH</h3></td>
            <td><code>33</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_POOR_CHANNEL_CONDITIONS">
<td><h3 id="StatusCode.DENIED_POOR_CHANNEL_CONDITIONS" class="add-link hide-from-toc">DENIED_POOR_CHANNEL_CONDITIONS</h3></td>
            <td><code>34</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_QOS_NOT_SUPPORTED">
<td><h3 id="StatusCode.DENIED_QOS_NOT_SUPPORTED" class="add-link hide-from-toc">DENIED_QOS_NOT_SUPPORTED</h3></td>
            <td><code>35</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REQUEST_DECLINED">
<td><h3 id="StatusCode.REQUEST_DECLINED" class="add-link hide-from-toc">REQUEST_DECLINED</h3></td>
            <td><code>37</code></td>
            <td><p>36 reserved.</p>
</td>
        </tr>
        <tr id="StatusCode.INVALID_PARAMETERS">
<td><h3 id="StatusCode.INVALID_PARAMETERS" class="add-link hide-from-toc">INVALID_PARAMETERS</h3></td>
            <td><code>38</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECTED_WITH_SUGGESTED_CHANGES">
<td><h3 id="StatusCode.REJECTED_WITH_SUGGESTED_CHANGES" class="add-link hide-from-toc">REJECTED_WITH_SUGGESTED_CHANGES</h3></td>
            <td><code>39</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.STATUS_INVALID_ELEMENT">
<td><h3 id="StatusCode.STATUS_INVALID_ELEMENT" class="add-link hide-from-toc">STATUS_INVALID_ELEMENT</h3></td>
            <td><code>40</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.STATUS_INVALID_GROUP_CIPHER">
<td><h3 id="StatusCode.STATUS_INVALID_GROUP_CIPHER" class="add-link hide-from-toc">STATUS_INVALID_GROUP_CIPHER</h3></td>
            <td><code>41</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.STATUS_INVALID_PAIRWISE_CIPHER">
<td><h3 id="StatusCode.STATUS_INVALID_PAIRWISE_CIPHER" class="add-link hide-from-toc">STATUS_INVALID_PAIRWISE_CIPHER</h3></td>
            <td><code>42</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.STATUS_INVALID_AKMP">
<td><h3 id="StatusCode.STATUS_INVALID_AKMP" class="add-link hide-from-toc">STATUS_INVALID_AKMP</h3></td>
            <td><code>43</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.UNSUPPORTED_RSNE_VERSION">
<td><h3 id="StatusCode.UNSUPPORTED_RSNE_VERSION" class="add-link hide-from-toc">UNSUPPORTED_RSNE_VERSION</h3></td>
            <td><code>44</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.INVALID_RSNE_CAPABILITIES">
<td><h3 id="StatusCode.INVALID_RSNE_CAPABILITIES" class="add-link hide-from-toc">INVALID_RSNE_CAPABILITIES</h3></td>
            <td><code>45</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.STATUS_CIPHER_OUT_OF_POLICY">
<td><h3 id="StatusCode.STATUS_CIPHER_OUT_OF_POLICY" class="add-link hide-from-toc">STATUS_CIPHER_OUT_OF_POLICY</h3></td>
            <td><code>46</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECTED_FOR_DELAY_PERIOD">
<td><h3 id="StatusCode.REJECTED_FOR_DELAY_PERIOD" class="add-link hide-from-toc">REJECTED_FOR_DELAY_PERIOD</h3></td>
            <td><code>47</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DLS_NOT_ALLOWED">
<td><h3 id="StatusCode.DLS_NOT_ALLOWED" class="add-link hide-from-toc">DLS_NOT_ALLOWED</h3></td>
            <td><code>48</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.NOT_PRESENT">
<td><h3 id="StatusCode.NOT_PRESENT" class="add-link hide-from-toc">NOT_PRESENT</h3></td>
            <td><code>49</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.NOT_QOS_STA">
<td><h3 id="StatusCode.NOT_QOS_STA" class="add-link hide-from-toc">NOT_QOS_STA</h3></td>
            <td><code>50</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_LISTEN_INTERVAL_TOO_LARGE">
<td><h3 id="StatusCode.DENIED_LISTEN_INTERVAL_TOO_LARGE" class="add-link hide-from-toc">DENIED_LISTEN_INTERVAL_TOO_LARGE</h3></td>
            <td><code>51</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.STATUS_INVALID_FT_ACTION_FRAME_COUNT">
<td><h3 id="StatusCode.STATUS_INVALID_FT_ACTION_FRAME_COUNT" class="add-link hide-from-toc">STATUS_INVALID_FT_ACTION_FRAME_COUNT</h3></td>
            <td><code>52</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.STATUS_INVALID_PMKID">
<td><h3 id="StatusCode.STATUS_INVALID_PMKID" class="add-link hide-from-toc">STATUS_INVALID_PMKID</h3></td>
            <td><code>53</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.STATUS_INVALID_MDE">
<td><h3 id="StatusCode.STATUS_INVALID_MDE" class="add-link hide-from-toc">STATUS_INVALID_MDE</h3></td>
            <td><code>54</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.STATUS_INVALID_FTE">
<td><h3 id="StatusCode.STATUS_INVALID_FTE" class="add-link hide-from-toc">STATUS_INVALID_FTE</h3></td>
            <td><code>55</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REQUESTED_TCLAS_NOT_SUPPORTED_BY_AP">
<td><h3 id="StatusCode.REQUESTED_TCLAS_NOT_SUPPORTED_BY_AP" class="add-link hide-from-toc">REQUESTED_TCLAS_NOT_SUPPORTED_BY_AP</h3></td>
            <td><code>56</code></td>
            <td><p>56 is assigned to "REQUESTED_TCLAS_NOT_SUPPORTED_BY_AP" in 802.11-2016, duplicate with 80.
Name below is as listed in the 802.11 Assigned Numbers Authority database.</p>
</td>
        </tr>
        <tr id="StatusCode.INSUFFICIENT_TCLAS_PROCESSING_RESOURCES">
<td><h3 id="StatusCode.INSUFFICIENT_TCLAS_PROCESSING_RESOURCES" class="add-link hide-from-toc">INSUFFICIENT_TCLAS_PROCESSING_RESOURCES</h3></td>
            <td><code>57</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.TRY_ANOTHER_BSS">
<td><h3 id="StatusCode.TRY_ANOTHER_BSS" class="add-link hide-from-toc">TRY_ANOTHER_BSS</h3></td>
            <td><code>58</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.GAS_ADVERTISEMENT_PROTOCOL_NOT_SUPPORTED">
<td><h3 id="StatusCode.GAS_ADVERTISEMENT_PROTOCOL_NOT_SUPPORTED" class="add-link hide-from-toc">GAS_ADVERTISEMENT_PROTOCOL_NOT_SUPPORTED</h3></td>
            <td><code>59</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.NO_OUTSTANDING_GAS_REQUEST">
<td><h3 id="StatusCode.NO_OUTSTANDING_GAS_REQUEST" class="add-link hide-from-toc">NO_OUTSTANDING_GAS_REQUEST</h3></td>
            <td><code>60</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.GAS_RESPONSE_NOT_RECEIVED_FROM_SERVER">
<td><h3 id="StatusCode.GAS_RESPONSE_NOT_RECEIVED_FROM_SERVER" class="add-link hide-from-toc">GAS_RESPONSE_NOT_RECEIVED_FROM_SERVER</h3></td>
            <td><code>61</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.GAS_QUERY_TIMEOUT">
<td><h3 id="StatusCode.GAS_QUERY_TIMEOUT" class="add-link hide-from-toc">GAS_QUERY_TIMEOUT</h3></td>
            <td><code>62</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.GAS_QUERY_RESPONSE_TOO_LARGE">
<td><h3 id="StatusCode.GAS_QUERY_RESPONSE_TOO_LARGE" class="add-link hide-from-toc">GAS_QUERY_RESPONSE_TOO_LARGE</h3></td>
            <td><code>63</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECTED_HOME_WITH_SUGGESTED_CHANGES">
<td><h3 id="StatusCode.REJECTED_HOME_WITH_SUGGESTED_CHANGES" class="add-link hide-from-toc">REJECTED_HOME_WITH_SUGGESTED_CHANGES</h3></td>
            <td><code>64</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.SERVER_UNREACHABLE">
<td><h3 id="StatusCode.SERVER_UNREACHABLE" class="add-link hide-from-toc">SERVER_UNREACHABLE</h3></td>
            <td><code>65</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECTED_FOR_SSP_PERMISSIONS">
<td><h3 id="StatusCode.REJECTED_FOR_SSP_PERMISSIONS" class="add-link hide-from-toc">REJECTED_FOR_SSP_PERMISSIONS</h3></td>
            <td><code>67</code></td>
            <td><p>66 reserved.</p>
</td>
        </tr>
        <tr id="StatusCode.REFUSED_UNAUTHENTICATED_ACCESS_NOT_SUPPORTED">
<td><h3 id="StatusCode.REFUSED_UNAUTHENTICATED_ACCESS_NOT_SUPPORTED" class="add-link hide-from-toc">REFUSED_UNAUTHENTICATED_ACCESS_NOT_SUPPORTED</h3></td>
            <td><code>68</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.INVALID_RSNE">
<td><h3 id="StatusCode.INVALID_RSNE" class="add-link hide-from-toc">INVALID_RSNE</h3></td>
            <td><code>72</code></td>
            <td><p>69-71 reserved.</p>
</td>
        </tr>
        <tr id="StatusCode.U_APSD_COEXISTANCE_NOT_SUPPORTED">
<td><h3 id="StatusCode.U_APSD_COEXISTANCE_NOT_SUPPORTED" class="add-link hide-from-toc">U_APSD_COEXISTANCE_NOT_SUPPORTED</h3></td>
            <td><code>73</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.U_APSD_COEX_MODE_NOT_SUPPORTED">
<td><h3 id="StatusCode.U_APSD_COEX_MODE_NOT_SUPPORTED" class="add-link hide-from-toc">U_APSD_COEX_MODE_NOT_SUPPORTED</h3></td>
            <td><code>74</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.BAD_INTERVAL_WITH_U_APSD_COEX">
<td><h3 id="StatusCode.BAD_INTERVAL_WITH_U_APSD_COEX" class="add-link hide-from-toc">BAD_INTERVAL_WITH_U_APSD_COEX</h3></td>
            <td><code>75</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.ANTI_CLOGGING_TOKEN_REQUIRED">
<td><h3 id="StatusCode.ANTI_CLOGGING_TOKEN_REQUIRED" class="add-link hide-from-toc">ANTI_CLOGGING_TOKEN_REQUIRED</h3></td>
            <td><code>76</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.UNSUPPORTED_FINITE_CYCLIC_GROUP">
<td><h3 id="StatusCode.UNSUPPORTED_FINITE_CYCLIC_GROUP" class="add-link hide-from-toc">UNSUPPORTED_FINITE_CYCLIC_GROUP</h3></td>
            <td><code>77</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.CANNOT_FIND_ALTERNATIVE_TBTT">
<td><h3 id="StatusCode.CANNOT_FIND_ALTERNATIVE_TBTT" class="add-link hide-from-toc">CANNOT_FIND_ALTERNATIVE_TBTT</h3></td>
            <td><code>78</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.TRANSMISSION_FAILURE">
<td><h3 id="StatusCode.TRANSMISSION_FAILURE" class="add-link hide-from-toc">TRANSMISSION_FAILURE</h3></td>
            <td><code>79</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REQUESTED_TCLAS_NOT_SUPPORTED">
<td><h3 id="StatusCode.REQUESTED_TCLAS_NOT_SUPPORTED" class="add-link hide-from-toc">REQUESTED_TCLAS_NOT_SUPPORTED</h3></td>
            <td><code>80</code></td>
            <td><p>See assignment for 56.</p>
</td>
        </tr>
        <tr id="StatusCode.TCLAS_RESOURCES_EXHAUSTED">
<td><h3 id="StatusCode.TCLAS_RESOURCES_EXHAUSTED" class="add-link hide-from-toc">TCLAS_RESOURCES_EXHAUSTED</h3></td>
            <td><code>81</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECTED_WITH_SUGGESTED_BSS_TRANSITION">
<td><h3 id="StatusCode.REJECTED_WITH_SUGGESTED_BSS_TRANSITION" class="add-link hide-from-toc">REJECTED_WITH_SUGGESTED_BSS_TRANSITION</h3></td>
            <td><code>82</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECT_WITH_SCHEDULE">
<td><h3 id="StatusCode.REJECT_WITH_SCHEDULE" class="add-link hide-from-toc">REJECT_WITH_SCHEDULE</h3></td>
            <td><code>83</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECT_NO_WAKEUP_SPECIFIED">
<td><h3 id="StatusCode.REJECT_NO_WAKEUP_SPECIFIED" class="add-link hide-from-toc">REJECT_NO_WAKEUP_SPECIFIED</h3></td>
            <td><code>84</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.SUCCESS_POWER_SAVE_MODE">
<td><h3 id="StatusCode.SUCCESS_POWER_SAVE_MODE" class="add-link hide-from-toc">SUCCESS_POWER_SAVE_MODE</h3></td>
            <td><code>85</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.PENDING_ADMITTING_FST_SESSION">
<td><h3 id="StatusCode.PENDING_ADMITTING_FST_SESSION" class="add-link hide-from-toc">PENDING_ADMITTING_FST_SESSION</h3></td>
            <td><code>86</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.PERFORMING_FST_NOW">
<td><h3 id="StatusCode.PERFORMING_FST_NOW" class="add-link hide-from-toc">PERFORMING_FST_NOW</h3></td>
            <td><code>87</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.PENDING_GAP_IN_BA_WINDOW">
<td><h3 id="StatusCode.PENDING_GAP_IN_BA_WINDOW" class="add-link hide-from-toc">PENDING_GAP_IN_BA_WINDOW</h3></td>
            <td><code>88</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECT_U_PID_SETTING">
<td><h3 id="StatusCode.REJECT_U_PID_SETTING" class="add-link hide-from-toc">REJECT_U_PID_SETTING</h3></td>
            <td><code>89</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REFUSED_EXTERNAL_REASON">
<td><h3 id="StatusCode.REFUSED_EXTERNAL_REASON" class="add-link hide-from-toc">REFUSED_EXTERNAL_REASON</h3></td>
            <td><code>92</code></td>
            <td><p>90-91 reserved.</p>
</td>
        </tr>
        <tr id="StatusCode.REFUSED_AP_OUT_OF_MEMORY">
<td><h3 id="StatusCode.REFUSED_AP_OUT_OF_MEMORY" class="add-link hide-from-toc">REFUSED_AP_OUT_OF_MEMORY</h3></td>
            <td><code>93</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED">
<td><h3 id="StatusCode.REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED" class="add-link hide-from-toc">REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED</h3></td>
            <td><code>94</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.QUERY_RESPONSE_OUTSTANDING">
<td><h3 id="StatusCode.QUERY_RESPONSE_OUTSTANDING" class="add-link hide-from-toc">QUERY_RESPONSE_OUTSTANDING</h3></td>
            <td><code>95</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.REJECT_DSE_BAND">
<td><h3 id="StatusCode.REJECT_DSE_BAND" class="add-link hide-from-toc">REJECT_DSE_BAND</h3></td>
            <td><code>96</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.TCLAS_PROCESSING_TERMINATED">
<td><h3 id="StatusCode.TCLAS_PROCESSING_TERMINATED" class="add-link hide-from-toc">TCLAS_PROCESSING_TERMINATED</h3></td>
            <td><code>97</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.TS_SCHEDULE_CONFLICT">
<td><h3 id="StatusCode.TS_SCHEDULE_CONFLICT" class="add-link hide-from-toc">TS_SCHEDULE_CONFLICT</h3></td>
            <td><code>98</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_WITH_SUGGESTED_BAND_AND_CHANNEL">
<td><h3 id="StatusCode.DENIED_WITH_SUGGESTED_BAND_AND_CHANNEL" class="add-link hide-from-toc">DENIED_WITH_SUGGESTED_BAND_AND_CHANNEL</h3></td>
            <td><code>99</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.MCCAOP_RESERVATION_CONFLICT">
<td><h3 id="StatusCode.MCCAOP_RESERVATION_CONFLICT" class="add-link hide-from-toc">MCCAOP_RESERVATION_CONFLICT</h3></td>
            <td><code>100</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.MAF_LIMIT_EXCEEDED">
<td><h3 id="StatusCode.MAF_LIMIT_EXCEEDED" class="add-link hide-from-toc">MAF_LIMIT_EXCEEDED</h3></td>
            <td><code>101</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.MCCA_TRACK_LIMIT_EXCEEDED">
<td><h3 id="StatusCode.MCCA_TRACK_LIMIT_EXCEEDED" class="add-link hide-from-toc">MCCA_TRACK_LIMIT_EXCEEDED</h3></td>
            <td><code>102</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_DUE_TO_SPECTRUM_MANAGEMENT">
<td><h3 id="StatusCode.DENIED_DUE_TO_SPECTRUM_MANAGEMENT" class="add-link hide-from-toc">DENIED_DUE_TO_SPECTRUM_MANAGEMENT</h3></td>
            <td><code>103</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.DENIED_VHT_NOT_SUPPORTED">
<td><h3 id="StatusCode.DENIED_VHT_NOT_SUPPORTED" class="add-link hide-from-toc">DENIED_VHT_NOT_SUPPORTED</h3></td>
            <td><code>104</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.ENABLEMENT_DENIED">
<td><h3 id="StatusCode.ENABLEMENT_DENIED" class="add-link hide-from-toc">ENABLEMENT_DENIED</h3></td>
            <td><code>105</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.RESTRICTION_FROM_AUTHORIZED_GDB">
<td><h3 id="StatusCode.RESTRICTION_FROM_AUTHORIZED_GDB" class="add-link hide-from-toc">RESTRICTION_FROM_AUTHORIZED_GDB</h3></td>
            <td><code>106</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.AUTHORIZATION_DEENABLED">
<td><h3 id="StatusCode.AUTHORIZATION_DEENABLED" class="add-link hide-from-toc">AUTHORIZATION_DEENABLED</h3></td>
            <td><code>107</code></td>
            <td></td>
        </tr>
        <tr id="StatusCode.ENERGY_LIMITED_OPERATION_NOT_SUPPORTED">
<td><h3 id="StatusCode.ENERGY_LIMITED_OPERATION_NOT_SUPPORTED" class="add-link hide-from-toc">ENERGY_LIMITED_OPERATION_NOT_SUPPORTED</h3></td>
            <td><code>108</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.REJECTED_NDP_BLOCK_ACK_SUGGESTED">
<td><h3 id="StatusCode.REJECTED_NDP_BLOCK_ACK_SUGGESTED" class="add-link hide-from-toc">REJECTED_NDP_BLOCK_ACK_SUGGESTED</h3></td>
            <td><code>109</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.REJECTED_MAX_AWAY_DURATION_UNACCEPTABLE">
<td><h3 id="StatusCode.REJECTED_MAX_AWAY_DURATION_UNACCEPTABLE" class="add-link hide-from-toc">REJECTED_MAX_AWAY_DURATION_UNACCEPTABLE</h3></td>
            <td><code>110</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.FLOW_CONTROL_OPERATION_SUPPORTED">
<td><h3 id="StatusCode.FLOW_CONTROL_OPERATION_SUPPORTED" class="add-link hide-from-toc">FLOW_CONTROL_OPERATION_SUPPORTED</h3></td>
            <td><code>111</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.FILS_AUTHENTICATION_FAILURE">
<td><h3 id="StatusCode.FILS_AUTHENTICATION_FAILURE" class="add-link hide-from-toc">FILS_AUTHENTICATION_FAILURE</h3></td>
            <td><code>112</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.UNKNOWN_AUTHENTICATION_SERVER">
<td><h3 id="StatusCode.UNKNOWN_AUTHENTICATION_SERVER" class="add-link hide-from-toc">UNKNOWN_AUTHENTICATION_SERVER</h3></td>
            <td><code>113</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.DENIED_NOTIFICATION_PERIOD_ALLOCATION">
<td><h3 id="StatusCode.DENIED_NOTIFICATION_PERIOD_ALLOCATION" class="add-link hide-from-toc">DENIED_NOTIFICATION_PERIOD_ALLOCATION</h3></td>
            <td><code>116</code></td>
            <td><p>114-115 reserved.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.DENIED_CHANNEL_SPLITTING">
<td><h3 id="StatusCode.DENIED_CHANNEL_SPLITTING" class="add-link hide-from-toc">DENIED_CHANNEL_SPLITTING</h3></td>
            <td><code>117</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.DENIED_ALLOCATION">
<td><h3 id="StatusCode.DENIED_ALLOCATION" class="add-link hide-from-toc">DENIED_ALLOCATION</h3></td>
            <td><code>118</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.CMMG_FEATURES_NOT_SUPPORTED">
<td><h3 id="StatusCode.CMMG_FEATURES_NOT_SUPPORTED" class="add-link hide-from-toc">CMMG_FEATURES_NOT_SUPPORTED</h3></td>
            <td><code>119</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.GAS_FRAGMENT_NOT_AVAILABLE">
<td><h3 id="StatusCode.GAS_FRAGMENT_NOT_AVAILABLE" class="add-link hide-from-toc">GAS_FRAGMENT_NOT_AVAILABLE</h3></td>
            <td><code>120</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.SUCCESS_CAG_VERSIONS_MATCH">
<td><h3 id="StatusCode.SUCCESS_CAG_VERSIONS_MATCH" class="add-link hide-from-toc">SUCCESS_CAG_VERSIONS_MATCH</h3></td>
            <td><code>121</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.GLK_NOT_AUTHORIZED">
<td><h3 id="StatusCode.GLK_NOT_AUTHORIZED" class="add-link hide-from-toc">GLK_NOT_AUTHORIZED</h3></td>
            <td><code>122</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.UNKNOWN_PASSWORD_IDENTIFIER">
<td><h3 id="StatusCode.UNKNOWN_PASSWORD_IDENTIFIER" class="add-link hide-from-toc">UNKNOWN_PASSWORD_IDENTIFIER</h3></td>
            <td><code>123</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.DENIED_LOCAL_MAC_ADDRESS_POLICY_VIOLATION">
<td><h3 id="StatusCode.DENIED_LOCAL_MAC_ADDRESS_POLICY_VIOLATION" class="add-link hide-from-toc">DENIED_LOCAL_MAC_ADDRESS_POLICY_VIOLATION</h3></td>
            <td><code>125</code></td>
            <td><p>124 reserved.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.SAE_HASH_TO_ELEMENT">
<td><h3 id="StatusCode.SAE_HASH_TO_ELEMENT" class="add-link hide-from-toc">SAE_HASH_TO_ELEMENT</h3></td>
            <td><code>126</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.TCLAS_PROCESSING_TERMINATED_INSUFFICIENT_QOS">
<td><h3 id="StatusCode.TCLAS_PROCESSING_TERMINATED_INSUFFICIENT_QOS" class="add-link hide-from-toc">TCLAS_PROCESSING_TERMINATED_INSUFFICIENT_QOS</h3></td>
            <td><code>128</code></td>
            <td><p>127 reserved.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.TCLAS_PROCESSING_TERMINATED_POLICY_CONFLICT">
<td><h3 id="StatusCode.TCLAS_PROCESSING_TERMINATED_POLICY_CONFLICT" class="add-link hide-from-toc">TCLAS_PROCESSING_TERMINATED_POLICY_CONFLICT</h3></td>
            <td><code>129</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="StatusCode.JOIN_FAILURE">
<td><h3 id="StatusCode.JOIN_FAILURE" class="add-link hide-from-toc">JOIN_FAILURE</h3></td>
            <td><code>256</code></td>
            <td><h2>Reserved values we will use for our own purposes.</h2>
<p>Failure when joining the BSS.</p>
</td>
        </tr>
        <tr id="StatusCode.SPURIOUS_DEAUTH_OR_DISASSOC">
<td><h3 id="StatusCode.SPURIOUS_DEAUTH_OR_DISASSOC" class="add-link hide-from-toc">SPURIOUS_DEAUTH_OR_DISASSOC</h3></td>
            <td><code>257</code></td>
            <td><p>Authenticate or associate fails due to spurious deauth or diassoc.</p>
</td>
        </tr>
        <tr id="StatusCode.CANCELED">
<td><h3 id="StatusCode.CANCELED" class="add-link hide-from-toc">CANCELED</h3></td>
            <td><code>258</code></td>
            <td><p>Connect attempt is canceled</p>
</td>
        </tr>
        <tr id="StatusCode.ESTABLISH_RSNA_FAILURE">
<td><h3 id="StatusCode.ESTABLISH_RSNA_FAILURE" class="add-link hide-from-toc">ESTABLISH_RSNA_FAILURE</h3></td>
            <td><code>259</code></td>
            <td><p>Failure establishing security association</p>
</td>
        </tr>
        <tr id="StatusCode.OWE_HANDSHAKE_FAILURE">
<td><h3 id="StatusCode.OWE_HANDSHAKE_FAILURE" class="add-link hide-from-toc">OWE_HANDSHAKE_FAILURE</h3></td>
            <td><code>260</code></td>
            <td><p>Failure initiating OWE handshake or receiving public key from peer</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
        <tr id="StatusCode.NO_ACK_FROM_PEER">
<td><h3 id="StatusCode.NO_ACK_FROM_PEER" class="add-link hide-from-toc">NO_ACK_FROM_PEER</h3></td>
            <td><code>261</code></td>
            <td><p>No 802.11 MAC-level acknowledgment received from peer.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="StatusCode.RESPONSE_TIMEOUT">
<td><h3 id="StatusCode.RESPONSE_TIMEOUT" class="add-link hide-from-toc">RESPONSE_TIMEOUT</h3></td>
            <td><code>262</code></td>
            <td><p>Timed out waiting for management response frame from peer.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="StatusCode.UNEXPECTED_RESPONSE">
<td><h3 id="StatusCode.UNEXPECTED_RESPONSE" class="add-link hide-from-toc">UNEXPECTED_RESPONSE</h3></td>
            <td><code>263</code></td>
            <td><p>Received an unexpected or out-of-sequence response from peer.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="StatusCode.INTERNAL_FAILURE">
<td><h3 id="StatusCode.INTERNAL_FAILURE" class="add-link hide-from-toc">INTERNAL_FAILURE</h3></td>
            <td><code>264</code></td>
            <td><p>Connect attempt failed due to an unspecified client, driver, or firmware error.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### WlanAccessCategory [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanAccessCategory data-text="WlanAccessCategory"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=58)*
<p>IEEE Std 802.11-2020 9.4.2.173</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanAccessCategory.BACKGROUND">
<td><h3 id="WlanAccessCategory.BACKGROUND" class="add-link hide-from-toc">BACKGROUND</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WlanAccessCategory.BEST_EFFORT">
<td><h3 id="WlanAccessCategory.BEST_EFFORT" class="add-link hide-from-toc">BEST_EFFORT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="WlanAccessCategory.VIDEO">
<td><h3 id="WlanAccessCategory.VIDEO" class="add-link hide-from-toc">VIDEO</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="WlanAccessCategory.VOICE">
<td><h3 id="WlanAccessCategory.VOICE" class="add-link hide-from-toc">VOICE</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### WlanBand [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanBand data-text="WlanBand"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=76)*
<p>Identifies a frequency band in metadata of various operations.</p>
<p>Examples of this enum in use are labeling scan results or reporting
a driver capabilities from various frequency bands.</p>
<p>NOTE: This enum is similar to the Band ID field defined in
IEEE Std 802.11-2016 9.4.1.46, but its values are not the same.</p>
<p>TODO(https://fxbug.dev/376442944): Create a spec-compliant Band ID type
and migrate the platform to use it.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanBand.TWO_GHZ">
<td><h3 id="WlanBand.TWO_GHZ" class="add-link hide-from-toc">TWO_GHZ</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="WlanBand.FIVE_GHZ">
<td><h3 id="WlanBand.FIVE_GHZ" class="add-link hide-from-toc">FIVE_GHZ</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### WlanPhyType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanPhyType data-text="WlanPhyType"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=176)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>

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


## **TABLES**

### SetKeyDescriptor  {#SetKeyDescriptor data-text="SetKeyDescriptor"}


*Defined in [fuchsia.wlan.ieee80211/fields.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=93)*
<p>IEEE Std 802.11-2020 6.3.19.1.2</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SetKeyDescriptor.key">
<td><h3 id="SetKeyDescriptor.key" class="add-link hide-from-toc">1</h3></td>
            <td><code>key</code></td>
            <td>
                <code>vector&lt;uint8&gt;:32</code>
            </td>
            <td><p>The key value as bytes.
802.11 specifies a bit string for this field, but we represent it as a byte array for
convenience.
Required.</p>
</td>
        </tr>
        <tr id="SetKeyDescriptor.key_id">
<td><h3 id="SetKeyDescriptor.key_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>key_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Index for rotating keys, e.g. group keys.
This value is always 0 for key types which aren't rotating, e.g. pairwise keys.
Required.</p>
</td>
        </tr>
        <tr id="SetKeyDescriptor.key_type">
<td><h3 id="SetKeyDescriptor.key_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>key_type</code></td>
            <td>
                <code><a class='link' href='#KeyType'>KeyType</a></code>
            </td>
            <td><p>Whether this key is a pairwise, group or peer key.
Required.</p>
</td>
        </tr>
        <tr id="SetKeyDescriptor.peer_addr">
<td><h3 id="SetKeyDescriptor.peer_addr" class="add-link hide-from-toc">4</h3></td>
            <td><code>peer_addr</code></td>
            <td>
                <code><a class='link' href='#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The peer MAC address for pairwise and peer keys.
For group keys this value is always the broadcast address.
Required.</p>
</td>
        </tr>
        <tr id="SetKeyDescriptor.rsc">
<td><h3 id="SetKeyDescriptor.rsc" class="add-link hide-from-toc">5</h3></td>
            <td><code>rsc</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Receive Sequence Counter for group keys only.
In all other cases the RSC will be 0.
Optional.</p>
</td>
        </tr>
        <tr id="SetKeyDescriptor.cipher_oui">
<td><h3 id="SetKeyDescriptor.cipher_oui" class="add-link hide-from-toc">6</h3></td>
            <td><code>cipher_oui</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;3&gt;</code>
            </td>
            <td><p>IEEE Cipher suite selector. See IEEE Std 802.11-2016, 9.4.2.25.2, Table 9-131
Required.</p>
</td>
        </tr>
        <tr id="SetKeyDescriptor.cipher_type">
<td><h3 id="SetKeyDescriptor.cipher_type" class="add-link hide-from-toc">7</h3></td>
            <td><code>cipher_type</code></td>
            <td>
                <code><a class='link' href='#CipherSuiteType'>CipherSuiteType</a></code>
            </td>
            <td><p>The cipher type.
Required.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="CCMP_128_MIC_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=73">CCMP_128_MIC_LEN</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="CCMP_256_MIC_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=75">CCMP_256_MIC_LEN</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="CCMP_HDR_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=69">CCMP_HDR_LEN</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>IEEE Std 802.11-2016 12.5.3.2</p>
</td>
        </tr>
        <tr id="CCMP_PN_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=71">CCMP_PN_LEN</a></td>
                <td>
                    <code>6</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="HT_CAP_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=80">HT_CAP_LEN</a></td>
                <td>
                    <code>26</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="HT_OP_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=84">HT_OP_LEN</a></td>
                <td>
                    <code>22</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAC_ADDR_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=29">MAC_ADDR_LEN</a></td>
                <td>
                    <code>6</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_KEY_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=102">MAX_KEY_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>
</td>
        </tr>
        <tr id="MAX_MESH_ID_BYTE_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=34">MAX_MESH_ID_BYTE_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>IEEE Std 802.11-2016, 9.4.2.99</p>
</td>
        </tr>
        <tr id="MAX_MGMT_FRAME_MAC_HEADER_BYTE_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=48">MAX_MGMT_FRAME_MAC_HEADER_BYTE_LEN</a></td>
                <td>
                    <code>28</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>IEEE Std 802.11-2016, 9.3.3.2</p>
</td>
        </tr>
        <tr id="MAX_MMPDU_BYTE_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=38">MAX_MMPDU_BYTE_LEN</a></td>
                <td>
                    <code>2304</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>IEEE Std 802.11-2016, 9.2.4.7</p>
</td>
        </tr>
        <tr id="MAX_SSID_BYTE_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=13">MAX_SSID_BYTE_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>IEEE Std 802.11-2016, 9.4.2.2
The maximum length of an SSID is 32 bytes, even when the SSID should be
interpreted using UTF-8 encoding (see Table 9-135). While every length in
the 802.11 standard is byte oriented, the word BYTE is included in the
name of this constant to emphasize the importance that it not be applied
to the length of a UTF-8 encoded string.</p>
</td>
        </tr>
        <tr id="MAX_SUPPORTED_BASIC_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=111">MAX_SUPPORTED_BASIC_RATES</a></td>
                <td>
                    <code>12</code>
                </td>
                <td><code>uint8</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>
</td>
        </tr>
        <tr id="MAX_UNIQUE_CHANNEL_NUMBERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=26">MAX_UNIQUE_CHANNEL_NUMBERS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The limit on the number of channels in a list of unique channel numbers is 256
since a channel number in IEEE 802.11-2016 cannot exceed one octet. See
IEEE 802.11-2016 9.4.2.18 Supported Channels element for an example element
that assumes a channel number does not exceed one octet.</p>
</td>
        </tr>
        <tr id="MAX_VHT_MPDU_BYTE_LEN_0">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=40">MAX_VHT_MPDU_BYTE_LEN_0</a></td>
                <td>
                    <code>3895</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_VHT_MPDU_BYTE_LEN_1">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=42">MAX_VHT_MPDU_BYTE_LEN_1</a></td>
                <td>
                    <code>7991</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_VHT_MPDU_BYTE_LEN_2">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=44">MAX_VHT_MPDU_BYTE_LEN_2</a></td>
                <td>
                    <code>11454</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="OUI_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=97">OUI_LEN</a></td>
                <td>
                    <code>3</code>
                </td>
                <td><code>uint8</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>
</td>
        </tr>
        <tr id="SSID_LIST_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=19">SSID_LIST_MAX</a></td>
                <td>
                    <code>84</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The limit on the number of SSIDs is 84 because an SSID List IE can contain no
more than 84 one byte SSIDs. (Specifying a zero byte SSID in an SSID List with
more than one SSID is valid but unnecessary since it is the wildcard SSID.)</p>
</td>
        </tr>
        <tr id="TIDS_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=65">TIDS_MAX</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>IEEE Std 802.11-2016, 9.2.4.5</p>
</td>
        </tr>
        <tr id="VHT_CAP_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=88">VHT_CAP_LEN</a></td>
                <td>
                    <code>12</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="VHT_OP_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=92">VHT_OP_LEN</a></td>
                <td>
                    <code>5</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="WLAN_IE_BODY_MAX_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=61">WLAN_IE_BODY_MAX_LEN</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="WLAN_IE_MAX_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=59">WLAN_IE_MAX_LEN</a></td>
                <td>
                    <code>257</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>IEEE Std 802.11-2016, 9.4.2.25.1
IEEE mentions that an element body maximum length is 255 octets in the RSN element
section, but not in a dedicated section.
Since the IE header is two octets, the whole IE max length is 257 octets.</p>
</td>
        </tr>
        <tr id="WLAN_MSDU_MAX_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=52">WLAN_MSDU_MAX_LEN</a></td>
                <td>
                    <code>2304</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>IEEE Std 802.11-2016, Table 9-19</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CapabilityInfo">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=141">CapabilityInfo</a></td>
            <td>
                <code>uint16</code></td>
            <td><p>Corresponds to the Capability Information field defined by IEEE Std 802.11-2020, 9.4.1.4.
This contains subfields that indicate support for requested or optional capabilities.</p>
<p>TODO(https://fxbug.dev/367315525) Consider making this a bitfield.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MacAddr">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=30">MacAddr</a></td>
            <td>
                <code>array</code>[<code><a class='link' href='#MAC_ADDR_LEN'>MAC_ADDR_LEN</a></code>]</td>
            <td></td>
        </tr>
        <tr id="Ssid">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/fields.fidl;l=6">Ssid</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_SSID_BYTE_LEN'>MAX_SSID_BYTE_LEN</a></code>]</td>
            <td></td>
        </tr>
</table>
