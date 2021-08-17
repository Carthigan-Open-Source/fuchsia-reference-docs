<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.tap



## **PROTOCOLS**

## WlantapCtl {#WlantapCtl}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=28)*

<p>Instruct the wlantap-ctl device to creates a fake wlantap-phy device based on the
<code>WlantapPhyConfig</code> passed in. The newly created wlantap-phy device will use the channel to
allow a <code>WlantapPhy</code> client to observe and control its behavior.</p>


### CreatePhy {#WlantapCtl.CreatePhy}



#### Request {#WlantapCtl.CreatePhy_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#WlantapPhyConfig'>WlantapPhyConfig</a></code>
            </td>
        </tr><tr>
            <td><code>proxy</code></td>
            <td>
                <code>request&lt;<a class='link' href='#WlantapPhy'>WlantapPhy</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#WlantapCtl.CreatePhy_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## WlantapPhy {#WlantapPhy}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=114)*

<p>Allow the test program to observe and control the behavior of the wlantap-phy device.
A wlantap-phy device is a special vendor device and its driver (Fuchsia being the vendor)
used for testing purpose.
Implements a subset of <code>wlanmac_ifc_t</code> and <code>wlanmac_protocol_ops_t</code> in
//garnet/lib/wlan/protocol/include/wlan/protocol/mac.h
Implements a subset of <code>WlanphyImpl</code> protocol in
//zircon/system/banjo/fuchsia.hardware.wlanphyimpl/wlanphy-impl.banjo</p>


### ConfigureBss {#WlantapPhy.ConfigureBss}

<p>AP: The device is to use args.config as a template for beacon frames.
Client: The device is to be configured with this BSS as it peer.</p>




#### Response {#WlantapPhy.ConfigureBss_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#ConfigureBssArgs'>ConfigureBssArgs</a></code>
            </td>
        </tr></table>

### ReportTxStatus {#WlantapPhy.ReportTxStatus}

<p>For rate selection (Minstrel), the device's last frame transmission is a success/failure,
with a certain number of retries.</p>


#### Request {#WlantapPhy.ReportTxStatus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>wlanmac_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>txs</code></td>
            <td>
                <code><a class='link' href='#WlanTxStatus'>WlanTxStatus</a></code>
            </td>
        </tr></table>



### Rx {#WlantapPhy.Rx}

<p>The device &quot;receives&quot; a frame &quot;over the air&quot; and pass it up to driver.</p>


#### Request {#WlantapPhy.Rx_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>wlanmac_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#WlanRxInfo'>WlanRxInfo</a></code>
            </td>
        </tr></table>



### SetChannel {#WlantapPhy.SetChannel}

<p>The device is to switch to the specified channel.</p>




#### Response {#WlantapPhy.SetChannel_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#SetChannelArgs'>SetChannelArgs</a></code>
            </td>
        </tr></table>

### SetCountry {#WlantapPhy.SetCountry}

<p>The device is to change its radio and power settings to conform to the regulation of the
specified country.</p>




#### Response {#WlantapPhy.SetCountry_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#SetCountryArgs'>SetCountryArgs</a></code>
            </td>
        </tr></table>

### SetKey {#WlantapPhy.SetKey}

<p>The device is to install the keys (often coming from RSN, exceptions apply).</p>




#### Response {#WlantapPhy.SetKey_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#SetKeyArgs'>SetKeyArgs</a></code>
            </td>
        </tr></table>

### Shutdown {#WlantapPhy.Shutdown}

<p>Shutdown the phy device so that it does not respond to any further calls.
Once shutdown, there is no way to restart the device.
It can only be called at the end of a test.</p>


#### Request {#WlantapPhy.Shutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#WlantapPhy.Shutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Status {#WlantapPhy.Status}

<p>The device report its status to the driver. (Not used).</p>


#### Request {#WlantapPhy.Status_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>wlanmac_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>st</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### Tx {#WlantapPhy.Tx}

<p>The device is to send a frame &quot;over the air&quot;.</p>




#### Response {#WlantapPhy.Tx_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#TxArgs'>TxArgs</a></code>
            </td>
        </tr></table>

### WlanmacStart {#WlantapPhy.WlanmacStart}

<p>The device created by its parent device (wlantap-phy: wlanphy) is
detected and being connected by wlanstack/wlancfg.
The device is to enter the &quot;running&quot; state.</p>




#### Response {#WlantapPhy.WlanmacStart_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#WlanmacStartArgs'>WlanmacStartArgs</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ConfigureBssArgs  {#ConfigureBssArgs data-text="ConfigureBssArgs"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=191)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ConfigureBssArgs.wlanmac_id">
            <td><code>wlanmac_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ConfigureBssArgs.config">
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#BssConfig'>BssConfig</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetChannelArgs  {#SetChannelArgs data-text="SetChannelArgs"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=186)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetChannelArgs.wlanmac_id">
            <td><code>wlanmac_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetChannelArgs.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanChannel'>WlanChannel</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetCountryArgs  {#SetCountryArgs data-text="SetCountryArgs"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=103)*

<p>Country code the device is to switch to.
These values are populated by the wlantap driver and should not be specified manually.
See also phy.fidl CountryCode.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetCountryArgs.alpha2">
            <td><code>alpha2</code></td>
            <td>
                <code>uint8[2]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetKeyArgs  {#SetKeyArgs data-text="SetKeyArgs"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=196)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetKeyArgs.wlanmac_id">
            <td><code>wlanmac_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetKeyArgs.config">
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#WlanKeyConfig'>WlanKeyConfig</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TxArgs  {#TxArgs data-text="TxArgs"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=181)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TxArgs.wlanmac_id">
            <td><code>wlanmac_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TxArgs.packet">
            <td><code>packet</code></td>
            <td>
                <code><a class='link' href='#WlanTxPacket'>WlanTxPacket</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanKeyConfig  {#WlanKeyConfig data-text="WlanKeyConfig"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=73)*

<p>Configuration pertaining to security keys, often used by RSN and other secure authentication.
These values are populated by the wlantap driver and should not be specified manually.
See wlan_key_config_t for details about each field.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanKeyConfig.protection">
            <td><code>protection</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.cipher_oui">
            <td><code>cipher_oui</code></td>
            <td>
                <code>uint8[3]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.cipher_type">
            <td><code>cipher_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.key_type">
            <td><code>key_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.peer_addr">
            <td><code>peer_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.key_idx">
            <td><code>key_idx</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.key">
            <td><code>key</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanRxInfo  {#WlanRxInfo data-text="WlanRxInfo"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=40)*

<p>Information pertaining to incoming packets. One WlanRxInfo is associated with each packet.
You are encouraged to use the default value in //src/connectivity/wlan/testing/hw-sim/src/lib.rs
See wlan_rx_info_t for details about each field.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanRxInfo.rx_flags">
            <td><code>rx_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.valid_fields">
            <td><code>valid_fields</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.phy">
            <td><code>phy</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.data_rate">
            <td><code>data_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanChannel'>WlanChannel</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.mcs">
            <td><code>mcs</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.snr_dbh">
            <td><code>snr_dbh</code></td>
            <td>
                <code>int16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanTxInfo  {#WlanTxInfo data-text="WlanTxInfo"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=54)*

<p>Instruction from generic WLAN driver on how to send a packet. One WlanTxInfo per packet.
These values are populated by the wlantap driver and should not be specified manually.
See wlan_tx_info_t for details about each field.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanTxInfo.tx_flags">
            <td><code>tx_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanTxInfo.valid_fields">
            <td><code>valid_fields</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanTxInfo.tx_vector_idx">
            <td><code>tx_vector_idx</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanTxInfo.phy">
            <td><code>phy</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanTxInfo.cbw">
            <td><code>cbw</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanTxInfo.mcs">
            <td><code>mcs</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanTxPacket  {#WlanTxPacket data-text="WlanTxPacket"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=65)*

<p>An outgoing packet that is to be &quot;sent&quot; by the wlantap device. <code>data</code> contains the packet
in its wire format.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanTxPacket.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanTxPacket.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#WlanTxInfo'>WlanTxInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanTxStatus  {#WlanTxStatus data-text="WlanTxStatus"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=94)*

<p>TX status report used by Minstrel rate selection algorithm. One report per packet.
You are encouraged to use the default value in //src/connectivity/wlan/testing/hw-sim/src/lib.rs
See wlan_tx_status_t for details about each field.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanTxStatus.peer_addr">
            <td><code>peer_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanTxStatus.tx_status_entries">
            <td><code>tx_status_entries</code></td>
            <td>
                <code>[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanTxStatus.success">
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanTxStatusEntry  {#WlanTxStatusEntry data-text="WlanTxStatusEntry"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=86)*

<p>One entry in a WlanTxStatus report, 1 report can contain up to 8 entries (see below).
These values are populated by the wlantap driver and should not be specified manually.
See wlan_tx_status_entry_t for details about each field.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanTxStatusEntry.tx_vec_idx">
            <td><code>tx_vec_idx</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanTxStatusEntry.attempts">
            <td><code>attempts</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanmacStartArgs  {#WlanmacStartArgs data-text="WlanmacStartArgs"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=201)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanmacStartArgs.wlanmac_id">
            <td><code>wlanmac_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlantapPhyConfig  {#WlantapPhyConfig data-text="WlantapPhyConfig"}
*Defined in [fuchsia.wlan.tap/wlantap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.tap/wlantap.fidl;l=13)*

<p>Describes the capabilities of the fake wlantap-phy device to be created.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlantapPhyConfig.iface_mac_addr">
            <td><code>iface_mac_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlantapPhyConfig.mac_role">
            <td><code>mac_role</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.device/'>fuchsia.wlan.device</a>/<a class='link' href='../fuchsia.wlan.device/#MacRole'>MacRole</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlantapPhyConfig.supported_phys">
            <td><code>supported_phys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.device/'>fuchsia.wlan.device</a>/<a class='link' href='../fuchsia.wlan.device/#SupportedPhy'>SupportedPhy</a>&gt;[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlantapPhyConfig.driver_features">
            <td><code>driver_features</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#DriverFeature'>DriverFeature</a>&gt;[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlantapPhyConfig.caps">
            <td><code>caps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.device/'>fuchsia.wlan.device</a>/<a class='link' href='../fuchsia.wlan.device/#Capability'>Capability</a>&gt;[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlantapPhyConfig.bands">
            <td><code>bands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.device/'>fuchsia.wlan.device</a>/<a class='link' href='../fuchsia.wlan.device/#BandInfo'>BandInfo</a>&gt;[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlantapPhyConfig.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlantapPhyConfig.quiet">
            <td><code>quiet</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













