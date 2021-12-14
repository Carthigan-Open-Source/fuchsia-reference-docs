<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.common





## **STRUCTS**

### WlanChannel  {#WlanChannel data-text="WlanChannel"}
*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=39)*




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

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=45)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Band.WLAN_BAND_2GHZ">
            <td><code>WLAN_BAND_2GHZ</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Band.WLAN_BAND_5GHZ">
            <td><code>WLAN_BAND_5GHZ</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Band.WLAN_BAND_COUNT">
            <td><code>WLAN_BAND_COUNT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### ChannelBandwidth [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ChannelBandwidth}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=30)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ChannelBandwidth.CBW20">
            <td><code>CBW20</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ChannelBandwidth.CBW40">
            <td><code>CBW40</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ChannelBandwidth.CBW40BELOW">
            <td><code>CBW40BELOW</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ChannelBandwidth.CBW80">
            <td><code>CBW80</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ChannelBandwidth.CBW160">
            <td><code>CBW160</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ChannelBandwidth.CBW80P80">
            <td><code>CBW80P80</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>

### DriverFeature [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DriverFeature}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=58)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DriverFeature.SCAN_OFFLOAD">
            <td><code>SCAN_OFFLOAD</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.RATE_SELECTION">
            <td><code>RATE_SELECTION</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.SYNTH">
            <td><code>SYNTH</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.TX_STATUS_REPORT">
            <td><code>TX_STATUS_REPORT</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.DFS">
            <td><code>DFS</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.PROBE_RESP_OFFLOAD">
            <td><code>PROBE_RESP_OFFLOAD</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.SAE_SME_AUTH">
            <td><code>SAE_SME_AUTH</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.SAE_DRIVER_AUTH">
            <td><code>SAE_DRIVER_AUTH</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="DriverFeature.MFP">
            <td><code>MFP</code></td>
            <td><code>8</code></td>
            <td><p>Indicates support for management frame protection and IGTK.</p>

</td>
        </tr><tr id="DriverFeature.TEMP_SOFTMAC">
            <td><code>TEMP_SOFTMAC</code></td>
            <td><code>2718281828</code></td>
            <td><p>Temporary feature flag for driver to indicate this iface a SoftMAC device.
TODO(fxbug.dev/41640): Remove this flag once FullMAC drivers no longer use SME.</p>

</td>
        </tr></table>

### GuardInterval [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GuardInterval}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=76)*

<p>HT and VHT guard interval.
See IEEE 802.11-2016 Table 19-1 and Table 21-1.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="GuardInterval.LONG_GI">
            <td><code>LONG_GI</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="GuardInterval.SHORT_GI">
            <td><code>SHORT_GI</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### PHY [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PHY}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=17)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PHY.HR">
            <td><code>HR</code></td>
            <td><code>1</code></td>
            <td><p>IEEE 802.11b, used for DSSS, HR/DSSS, ERP-DSSS/CCK</p>

</td>
        </tr><tr id="PHY.ERP">
            <td><code>ERP</code></td>
            <td><code>2</code></td>
            <td><p>IEEE 802.11a/g, used for ERP-OFDM</p>

</td>
        </tr><tr id="PHY.HT">
            <td><code>HT</code></td>
            <td><code>3</code></td>
            <td><p>IEEE 802.11n</p>

</td>
        </tr><tr id="PHY.VHT">
            <td><code>VHT</code></td>
            <td><code>4</code></td>
            <td><p>IEEE 802.11ac</p>

</td>
        </tr><tr id="PHY.HEW">
            <td><code>HEW</code></td>
            <td><code>5</code></td>
            <td><p>IEEE 802.11ax</p>

</td>
        </tr></table>

### PowerSaveType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PowerSaveType}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=84)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PowerSaveType.PS_MODE_OFF">
            <td><code>PS_MODE_OFF</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="PowerSaveType.FAST_PS_MODE">
            <td><code>FAST_PS_MODE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="PowerSaveType.PS_POLL_MODE">
            <td><code>PS_POLL_MODE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### RequestStatus [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RequestStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RequestStatus.ACKNOWLEDGED">
            <td><code>ACKNOWLEDGED</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="RequestStatus.REJECTED_NOT_SUPPORTED">
            <td><code>REJECTED_NOT_SUPPORTED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="RequestStatus.REJECTED_INCOMPATIBLE_MODE">
            <td><code>REJECTED_INCOMPATIBLE_MODE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="RequestStatus.REJECTED_ALREADY_IN_USE">
            <td><code>REJECTED_ALREADY_IN_USE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="RequestStatus.REJECTED_DUPLICATE_REQUEST">
            <td><code>REJECTED_DUPLICATE_REQUEST</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### ScanType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ScanType}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common/wlan_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common/wlan_common.fidl;l=53)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ScanType.ACTIVE">
            <td><code>ACTIVE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ScanType.PASSIVE">
            <td><code>PASSIVE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>











