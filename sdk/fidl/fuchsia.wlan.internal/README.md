[TOC]

# fuchsia.wlan.internal




## **STRUCTS**

### BssDescription {#BssDescription}
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl#58)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BssDescription.bssid">
            <td><code>bssid</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.ssid">
            <td><code>ssid</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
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
        </tr><tr id="BssDescription.dtim_period">
            <td><code>dtim_period</code></td>
            <td>
                <code>uint8</code>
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
        </tr><tr id="BssDescription.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.country">
            <td><code>country</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.rsne">
            <td><code>rsne</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.vendor_ies">
            <td><code>vendor_ies</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td><p>All vendor info elements present in the beacon frame. E.g. this may include a WPA1 IE.
This slice should be a valid chain of IEs including IE headers for each element.</p>
</td>
            <td>No default</td>
        </tr><tr id="BssDescription.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.ht_op">
            <td><code>ht_op</code></td>
            <td>
                <code><a class='link' href='#HtOperation'>HtOperation</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BssDescription.vht_op">
            <td><code>vht_op</code></td>
            <td>
                <code><a class='link' href='#VhtOperation'>VhtOperation</a>?</code>
            </td>
            <td></td>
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
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl#38)*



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
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl#43)*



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
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl#48)*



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
*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl#53)*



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



## **ENUMS**

### BssTypes {#BssTypes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.internal/wlan_internal.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl#9)*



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
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl#22">HT_CAP_LEN</a></td>
            <td>
                    <code>26</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="HT_OP_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl#24">HT_OP_LEN</a></td>
            <td>
                    <code>22</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="RATES_MAX_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl#35">RATES_MAX_LEN</a></td>
            <td>
                    <code>22</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="VHT_CAP_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl#26">VHT_CAP_LEN</a></td>
            <td>
                    <code>12</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="VHT_OP_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl#28">VHT_OP_LEN</a></td>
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
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.internal/wlan_internal.fidl#19">CapabilityInfo</a></td>
            <td>
                <code>uint16</code></td>
            <td></td>
        </tr></table>

