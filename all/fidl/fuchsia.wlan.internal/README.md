[TOC]

# fuchsia.wlan.internal




## **STRUCTS**

### BssDescription {#BssDescription}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=58)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BssDescription.bssid">
            <td><code>bssid</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.bss_type">
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='#BssTypes'>BssTypes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.beacon_period">
            <td><code>beacon_period</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.timestamp">
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.local_time">
            <td><code>local_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.cap">
            <td><code>cap</code></td>
            <td>
                <code><a class='link' href='#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.ies">
            <td><code>ies</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>All info elements present in the beacon or probe response frame.</p>
</td>
            <td>No default</td>
        </tr><tr id="BssDescription.chan">
            <td><code>chan</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanChan'>WlanChan</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.snr_db">
            <td><code>snr_db</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HtCapabilities {#HtCapabilities}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=38)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HtCapabilities.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[26]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HtOperation {#HtOperation}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=43)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HtOperation.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[22]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VhtCapabilities {#VhtCapabilities}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=48)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VhtCapabilities.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[12]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VhtOperation {#VhtOperation}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=53)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VhtOperation.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[5]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WmmAcParams {#WmmAcParams}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=90)*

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

### WmmStatusResponse {#WmmStatusResponse}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=81)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WmmStatusResponse.apsd">
            <td><code>apsd</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WmmStatusResponse.ac_be_params">
            <td><code>ac_be_params</code></td>
            <td>
                <code><a class='link' href='#WmmAcParams'>WmmAcParams</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WmmStatusResponse.ac_bk_params">
            <td><code>ac_bk_params</code></td>
            <td>
                <code><a class='link' href='#WmmAcParams'>WmmAcParams</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WmmStatusResponse.ac_vi_params">
            <td><code>ac_vi_params</code></td>
            <td>
                <code><a class='link' href='#WmmAcParams'>WmmAcParams</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="WmmStatusResponse.ac_vo_params">
            <td><code>ac_vo_params</code></td>
            <td>
                <code><a class='link' href='#WmmAcParams'>WmmAcParams</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BssTypes {#BssTypes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BssTypes.INFRASTRUCTURE">
            <td><code>INFRASTRUCTURE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="BssTypes.PERSONAL">
            <td><code>PERSONAL</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="BssTypes.INDEPENDENT">
            <td><code>INDEPENDENT</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="BssTypes.MESH">
            <td><code>MESH</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="BssTypes.ANY_BSS">
            <td><code>ANY_BSS</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="HT_CAP_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=22">HT_CAP_LEN</a></td>
            <td>
                    <code>26</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="HT_OP_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=24">HT_OP_LEN</a></td>
            <td>
                    <code>22</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="RATES_MAX_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=35">RATES_MAX_LEN</a></td>
            <td>
                    <code>22</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="VHT_CAP_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=26">VHT_CAP_LEN</a></td>
            <td>
                    <code>12</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="VHT_OP_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=28">VHT_OP_LEN</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CapabilityInfo">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl;l=19">CapabilityInfo</a></td>
            <td>
                <code>uint16</code></td>
            <td></td>
        </tr></table>

