<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.common





## **STRUCTS**

### WlanChannel  {#WlanChannel data-text="WlanChannel"}
*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=52)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanChannel.primary">
            <td><code>primary</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanChannel.cbw">
            <td><code>cbw</code></td>
            <td>
                <code><a class='link' href='#ChannelBandwidth'>ChannelBandwidth</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanChannel.secondary80">
            <td><code>secondary80</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Band [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Band}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=58)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Band.WLAN_BAND_2GHZ">
            <td><h3 id="Band.WLAN_BAND_2GHZ" class="add-link hide-from-toc">WLAN_BAND_2GHZ</h3></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Band.WLAN_BAND_5GHZ">
            <td><h3 id="Band.WLAN_BAND_5GHZ" class="add-link hide-from-toc">WLAN_BAND_5GHZ</h3></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Band.WLAN_BAND_COUNT">
            <td><h3 id="Band.WLAN_BAND_COUNT" class="add-link hide-from-toc">WLAN_BAND_COUNT</h3></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### ChannelBandwidth [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ChannelBandwidth}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=43)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ChannelBandwidth.CBW20">
            <td><h3 id="ChannelBandwidth.CBW20" class="add-link hide-from-toc">CBW20</h3></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ChannelBandwidth.CBW40">
            <td><h3 id="ChannelBandwidth.CBW40" class="add-link hide-from-toc">CBW40</h3></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ChannelBandwidth.CBW40BELOW">
            <td><h3 id="ChannelBandwidth.CBW40BELOW" class="add-link hide-from-toc">CBW40BELOW</h3></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ChannelBandwidth.CBW80">
            <td><h3 id="ChannelBandwidth.CBW80" class="add-link hide-from-toc">CBW80</h3></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ChannelBandwidth.CBW160">
            <td><h3 id="ChannelBandwidth.CBW160" class="add-link hide-from-toc">CBW160</h3></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ChannelBandwidth.CBW80P80">
            <td><h3 id="ChannelBandwidth.CBW80P80" class="add-link hide-from-toc">CBW80P80</h3></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>

### DriverFeature [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DriverFeature}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=71)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DriverFeature.SCAN_OFFLOAD">
            <td><h3 id="DriverFeature.SCAN_OFFLOAD" class="add-link hide-from-toc">SCAN_OFFLOAD</h3></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.RATE_SELECTION">
            <td><h3 id="DriverFeature.RATE_SELECTION" class="add-link hide-from-toc">RATE_SELECTION</h3></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.SYNTH">
            <td><h3 id="DriverFeature.SYNTH" class="add-link hide-from-toc">SYNTH</h3></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.TX_STATUS_REPORT">
            <td><h3 id="DriverFeature.TX_STATUS_REPORT" class="add-link hide-from-toc">TX_STATUS_REPORT</h3></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.DFS">
            <td><h3 id="DriverFeature.DFS" class="add-link hide-from-toc">DFS</h3></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.PROBE_RESP_OFFLOAD">
            <td><h3 id="DriverFeature.PROBE_RESP_OFFLOAD" class="add-link hide-from-toc">PROBE_RESP_OFFLOAD</h3></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.SAE_SME_AUTH">
            <td><h3 id="DriverFeature.SAE_SME_AUTH" class="add-link hide-from-toc">SAE_SME_AUTH</h3></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.SAE_DRIVER_AUTH">
            <td><h3 id="DriverFeature.SAE_DRIVER_AUTH" class="add-link hide-from-toc">SAE_DRIVER_AUTH</h3></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.MFP">
            <td><h3 id="DriverFeature.MFP" class="add-link hide-from-toc">MFP</h3></td>
            <td><code>8</code></td>
            <td><p>Indicates support for management frame protection and IGTK.</p>

</td>
        </tr><tr id="DriverFeature.TEMP_SOFTMAC">
            <td><h3 id="DriverFeature.TEMP_SOFTMAC" class="add-link hide-from-toc">TEMP_SOFTMAC</h3></td>
            <td><code>2718281828</code></td>
            <td><p>Temporary feature flag for driver to indicate this iface a SoftMAC device.
TODO(fxbug.dev/41640): Remove this flag once FullMAC drivers no longer use SME.</p>

</td>
        </tr></table>

### GuardInterval [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GuardInterval}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=89)*

<p>HT and VHT guard interval.
See IEEE 802.11-2016 Table 19-1 and Table 21-1.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="GuardInterval.LONG_GI">
            <td><h3 id="GuardInterval.LONG_GI" class="add-link hide-from-toc">LONG_GI</h3></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="GuardInterval.SHORT_GI">
            <td><h3 id="GuardInterval.SHORT_GI" class="add-link hide-from-toc">SHORT_GI</h3></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### PHY [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PHY}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=17)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PHY.HR">
            <td><h3 id="PHY.HR" class="add-link hide-from-toc">HR</h3></td>
            <td><code>1</code></td>
            <td><p>IEEE 802.11b, used for DSSS, HR/DSSS, ERP-DSSS/CCK</p>

</td>
        </tr><tr id="PHY.ERP">
            <td><h3 id="PHY.ERP" class="add-link hide-from-toc">ERP</h3></td>
            <td><code>2</code></td>
            <td><p>IEEE 802.11a/g, used for ERP-OFDM</p>

</td>
        </tr><tr id="PHY.HT">
            <td><h3 id="PHY.HT" class="add-link hide-from-toc">HT</h3></td>
            <td><code>3</code></td>
            <td><p>IEEE 802.11n</p>

</td>
        </tr><tr id="PHY.VHT">
            <td><h3 id="PHY.VHT" class="add-link hide-from-toc">VHT</h3></td>
            <td><code>4</code></td>
            <td><p>IEEE 802.11ac</p>

</td>
        </tr><tr id="PHY.HEW">
            <td><h3 id="PHY.HEW" class="add-link hide-from-toc">HEW</h3></td>
            <td><code>5</code></td>
            <td><p>IEEE 802.11ax</p>

</td>
        </tr></table>

### PowerSaveType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PowerSaveType}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=97)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PowerSaveType.PS_MODE_OFF">
            <td><h3 id="PowerSaveType.PS_MODE_OFF" class="add-link hide-from-toc">PS_MODE_OFF</h3></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="PowerSaveType.FAST_PS_MODE">
            <td><h3 id="PowerSaveType.FAST_PS_MODE" class="add-link hide-from-toc">FAST_PS_MODE</h3></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="PowerSaveType.PS_POLL_MODE">
            <td><h3 id="PowerSaveType.PS_POLL_MODE" class="add-link hide-from-toc">PS_POLL_MODE</h3></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### RequestStatus [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RequestStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RequestStatus.ACKNOWLEDGED">
            <td><h3 id="RequestStatus.ACKNOWLEDGED" class="add-link hide-from-toc">ACKNOWLEDGED</h3></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="RequestStatus.REJECTED_NOT_SUPPORTED">
            <td><h3 id="RequestStatus.REJECTED_NOT_SUPPORTED" class="add-link hide-from-toc">REJECTED_NOT_SUPPORTED</h3></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="RequestStatus.REJECTED_INCOMPATIBLE_MODE">
            <td><h3 id="RequestStatus.REJECTED_INCOMPATIBLE_MODE" class="add-link hide-from-toc">REJECTED_INCOMPATIBLE_MODE</h3></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="RequestStatus.REJECTED_ALREADY_IN_USE">
            <td><h3 id="RequestStatus.REJECTED_ALREADY_IN_USE" class="add-link hide-from-toc">REJECTED_ALREADY_IN_USE</h3></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="RequestStatus.REJECTED_DUPLICATE_REQUEST">
            <td><h3 id="RequestStatus.REJECTED_DUPLICATE_REQUEST" class="add-link hide-from-toc">REJECTED_DUPLICATE_REQUEST</h3></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### ScanType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ScanType}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=66)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ScanType.ACTIVE">
            <td><h3 id="ScanType.ACTIVE" class="add-link hide-from-toc">ACTIVE</h3></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ScanType.PASSIVE">
            <td><h3 id="ScanType.PASSIVE" class="add-link hide-from-toc">PASSIVE</h3></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### WlanMacRole [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanMacRole}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=32)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanMacRole.CLIENT">
            <td><h3 id="WlanMacRole.CLIENT" class="add-link hide-from-toc">CLIENT</h3></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanMacRole.AP">
            <td><h3 id="WlanMacRole.AP" class="add-link hide-from-toc">AP</h3></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="WlanMacRole.MESH">
            <td><h3 id="WlanMacRole.MESH" class="add-link hide-from-toc">MESH</h3></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_SUPPORTED_MAC_ROLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=41">MAX_SUPPORTED_MAC_ROLES</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>This constant defines fixed length for arrays containing MAC roles supported by
PHY entities.</p>

</td>
        </tr>
    
</table>



