<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.wlan.mac



## **PROTOCOLS**

## Wlanmac {#Wlanmac}
*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=280)*



### ClearAssoc {#Wlanmac.ClearAssoc}

<p>Notifies MAC and PHY that the peer has been de-associated.</p>


#### Request {#Wlanmac.ClearAssoc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>peer_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
        </tr></table>


#### Response {#Wlanmac.ClearAssoc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigureAssoc {#Wlanmac.ConfigureAssoc}

<p>Notifies MAC and PHY parameters negotiated through a successful association</p>


#### Request {#Wlanmac.ConfigureAssoc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>assoc_ctx</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.wlan.info/'>fuchsia.hardware.wlan.info</a>/<a class='link' href='../fuchsia.hardware.wlan.info/#WlanAssocCtx'>WlanAssocCtx</a></code>
            </td>
        </tr></table>


#### Response {#Wlanmac.ConfigureAssoc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigureBeacon {#Wlanmac.ConfigureBeacon}

<p>Configures a Beacon frame in hardware to announce the BSS' existence.</p>
<ul>
<li>pkt: Pass <code>nullptr</code> to disable hardware Beacons. Used by software generated beacon.
TODO(fxbug.dev/29298): Rename to update_beacon.</li>
</ul>


#### Request {#Wlanmac.ConfigureBeacon_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>pkt</code></td>
            <td>
                <code><a class='link' href='#WlanTxPacket'>WlanTxPacket</a></code>
            </td>
        </tr></table>


#### Response {#Wlanmac.ConfigureBeacon_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigureBss {#Wlanmac.ConfigureBss}



#### Request {#Wlanmac.ConfigureBss_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#BssConfig'>BssConfig</a></code>
            </td>
        </tr></table>


#### Response {#Wlanmac.ConfigureBss_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### EnableBeaconing {#Wlanmac.EnableBeaconing}



#### Request {#Wlanmac.EnableBeaconing_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>bcn_cfg</code></td>
            <td>
                <code><a class='link' href='#WlanBcnConfig'>WlanBcnConfig</a></code>
            </td>
        </tr></table>


#### Response {#Wlanmac.EnableBeaconing_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Query {#Wlanmac.Query}

<p>Obtain information about the device and supported features
Safe to call at any time.</p>


#### Request {#Wlanmac.Query_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Wlanmac.Query_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#WlanmacInfo'>WlanmacInfo</a></code>
            </td>
        </tr></table>

### QueueTx {#Wlanmac.QueueTx}

<p>Queue the data for transmit. Return status indicates queue state:
ZX_ERR_SHOULD_WAIT: Packet is being enqueued.
ZX_OK: Packet has been enqueued.
Other: Packet could not be enqueued.</p>
<p>In the SHOULD_WAIT case the driver takes ownership of the wlan_tx_packet_t and must call
complete_tx() to return it once the enqueue is complete. complete_tx() may be used to return
the packet before transmission itself completes, and MUST NOT be called from within the
queue_tx() implementation.</p>
<p>queue_tx() may be called at any time after start() is called including from multiple threads
simultaneously.</p>


#### Request {#Wlanmac.QueueTx_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>pkt</code></td>
            <td>
                <code><a class='link' href='#WlanTxPacket'>WlanTxPacket</a></code>
            </td>
        </tr></table>


#### Response {#Wlanmac.QueueTx_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetChannel {#Wlanmac.SetChannel}



#### Request {#Wlanmac.SetChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>chan</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanChannel'>WlanChannel</a></code>
            </td>
        </tr></table>


#### Response {#Wlanmac.SetChannel_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetKey {#Wlanmac.SetKey}

<p>Specify a key for frame protection.</p>


#### Request {#Wlanmac.SetKey_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>key_config</code></td>
            <td>
                <code><a class='link' href='#WlanKeyConfig'>WlanKeyConfig</a></code>
            </td>
        </tr></table>


#### Response {#Wlanmac.SetKey_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Start {#Wlanmac.Start}

<p>Start wlanmac running with ifc_virt
Callbacks on ifc may be invoked from now until stop() is called</p>


#### Request {#Wlanmac.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ifc</code></td>
            <td>
                <code><a class='link' href='#WlanmacIfc'>WlanmacIfc</a></code>
            </td>
        </tr></table>


#### Response {#Wlanmac.Start_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>sme_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>

### StartHwScan {#Wlanmac.StartHwScan}

<p>Initiate a hardware scan</p>
<p>Once the scan starts, scan results will be delivered as beacon and probe response frames
via the regular rx path.</p>
<p>Unless an error is returned immediately, the driver will eventually
call wlanmac_ifc-&gt;hw_scan_complete()</p>


#### Request {#Wlanmac.StartHwScan_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>scan_config</code></td>
            <td>
                <code><a class='link' href='#WlanHwScanConfig'>WlanHwScanConfig</a></code>
            </td>
        </tr></table>


#### Response {#Wlanmac.StartHwScan_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Stop {#Wlanmac.Stop}

<p>Shut down a running wlanmac
Safe to call if the wlanmac is already stopped.</p>


#### Request {#Wlanmac.Stop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Wlanmac.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### UpdateWmmParams {#Wlanmac.UpdateWmmParams}

<p>Notifies change of WMM parameters for specified AC</p>


#### Request {#Wlanmac.UpdateWmmParams_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.wlan.info/'>fuchsia.hardware.wlan.info</a>/<a class='link' href='../fuchsia.hardware.wlan.info/#WlanAc'>WlanAc</a></code>
            </td>
        </tr><tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.wlan.info/'>fuchsia.hardware.wlan.info</a>/<a class='link' href='../fuchsia.hardware.wlan.info/#WlanWmmParams'>WlanWmmParams</a></code>
            </td>
        </tr></table>


#### Response {#Wlanmac.UpdateWmmParams_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## WlanmacIfc {#WlanmacIfc}
*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=234)*



### CompleteTx {#WlanmacIfc.CompleteTx}

<p>complete_tx() is called to return ownership of a packet to the wlan driver.
Return status indicates queue state:
ZX_OK: Packet has been enqueued.
Other: Packet could not be enqueued.</p>
<p>Upon a return of ZX_OK, the packet has been enqueued, but no information is returned as to
the completion state of the transmission itself.</p>


#### Request {#WlanmacIfc.CompleteTx_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>packet</code></td>
            <td>
                <code><a class='link' href='#WlanTxPacket'>WlanTxPacket</a></code>
            </td>
        </tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>


#### Response {#WlanmacIfc.CompleteTx_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### HwScanComplete {#WlanmacIfc.HwScanComplete}

<p>Reports completion of a hardware scan</p>


#### Request {#WlanmacIfc.HwScanComplete_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#WlanHwScanResult'>WlanHwScanResult</a></code>
            </td>
        </tr></table>



### Indication {#WlanmacIfc.Indication}

<p>Reports an indication of a status, state or action to the wlan driver.</p>


#### Request {#WlanmacIfc.Indication_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### Recv {#WlanmacIfc.Recv}

<p>Submit received data to the next driver. info must not be NULL.</p>


#### Request {#WlanmacIfc.Recv_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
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



### ReportTxStatus {#WlanmacIfc.ReportTxStatus}

<p>Reports the status of an attempted transmission.
|tx_status|: contains status info of one transmitted packet to one peer at one specific rate.</p>


#### Request {#WlanmacIfc.ReportTxStatus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>tx_status</code></td>
            <td>
                <code><a class='link' href='#WlanTxStatus'>WlanTxStatus</a></code>
            </td>
        </tr></table>



### Status {#WlanmacIfc.Status}

<p>Report the status of the wlanmac device.</p>


#### Request {#WlanmacIfc.Status_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#WlanmacIfc.Status_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### WlanBcnConfig  {#WlanBcnConfig data-text="WlanBcnConfig"}
*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=217)*

<p>Includes the information about beacon template.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanBcnConfig.tmpl">
            <td><code>tmpl</code></td>
            <td>
                <code><a class='link' href='#WlanTxPacket'>WlanTxPacket</a></code>
            </td>
            <td><p>Points to the beacon template. Since this is just the template, some packet content can
contain only minimum valid info. They will be changed later by hardware/firmware or software.
Note that the driver must copy the packet content into its own memory and cannot rely on
the pointers in the struct.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanBcnConfig.tim_ele_offset">
            <td><code>tim_ele_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>TIM offset (in bytes) to the start of |bcn_tmpl|. This points to the first byte of TIM IE,
which is the tag ID.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanBcnConfig.beacon_interval">
            <td><code>beacon_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>in TU</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanHwScanConfig  {#WlanHwScanConfig data-text="WlanHwScanConfig"}
*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=197)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanHwScanConfig.scan_type">
            <td><code>scan_type</code></td>
            <td>
                <code><a class='link' href='#WlanHwScanType'>WlanHwScanType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanHwScanConfig.num_channels">
            <td><code>num_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Number of channels in the |channels| array. Must be at least 1</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanHwScanConfig.channels">
            <td><code>channels</code></td>
            <td>
                <code>uint8[64]</code>
            </td>
            <td><p>Channel numbers to scan</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanHwScanConfig.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#CSsid'>CSsid</a></code>
            </td>
            <td><p>SSID for directed probe requests</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanHwScanResult  {#WlanHwScanResult data-text="WlanHwScanResult"}
*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=212)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanHwScanResult.code">
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#WlanHwScan'>WlanHwScan</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanKeyConfig  {#WlanKeyConfig data-text="WlanKeyConfig"}
*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=144)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanKeyConfig.bssid">
            <td><code>bssid</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The BSSID for which this key is relevant.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.protection">
            <td><code>protection</code></td>
            <td>
                <code><a class='link' href='#WlanProtection'>WlanProtection</a></code>
            </td>
            <td><p>Which path to protect: None, TX, RX, or TX and RX.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.cipher_oui">
            <td><code>cipher_oui</code></td>
            <td>
                <code>uint8[3]</code>
            </td>
            <td><p>IEEE Cipher suite selector.
See IEEE Std 802.11-2016, 9.4.2.25.2, Table 9-131</p>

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
                <code><a class='link' href='../fuchsia.hardware.wlan.info/'>fuchsia.hardware.wlan.info</a>/<a class='link' href='../fuchsia.hardware.wlan.info/#WlanKeyType'>WlanKeyType</a></code>
            </td>
            <td><p>Whether this key is a pairwise, group or peer key.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.peer_addr">
            <td><code>peer_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The peer MAC address for pairwise and peer keys.
For group keys this value is always the broadcast address.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.key_idx">
            <td><code>key_idx</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Index for rotating keys, e.g. group keys.
This value is always 0 for key types which aren't rotating, e.g. pairwise keys.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.key_len">
            <td><code>key_len</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.key">
            <td><code>key</code></td>
            <td>
                <code>uint8[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanKeyConfig.rsc">
            <td><code>rsc</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Receive Sequence Counter for group keys only.
In all other cases the RSC will be 0.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanRxInfo  {#WlanRxInfo data-text="WlanRxInfo"}
*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=51)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanRxInfo.rx_flags">
            <td><code>rx_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Receive flags. These represent boolean flags as opposed to enums or value-based info which
are represented below. Values should be taken from the WLAN_RX_INFO_FLAGS_* enum.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.valid_fields">
            <td><code>valid_fields</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Bitmask indicating which of the following fields are valid in this struct. Reserved flags
must be zero.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.phy">
            <td><code>phy</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The PHY format of the device at the time of the operation.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.data_rate">
            <td><code>data_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The data rate of the device, measured in units of 0.5 Mb/s.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanChannel'>WlanChannel</a></code>
            </td>
            <td><p>The channel of the device at the time of the operation. This field must be included.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.mcs">
            <td><code>mcs</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The modulation and coding scheme index of the device at the time of the operation. Depends
on the PHY format and channel width.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>Received Signal Strength Indicator.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanRxInfo.snr_dbh">
            <td><code>snr_dbh</code></td>
            <td>
                <code>int16</code>
            </td>
            <td><p>Signal-to-Noise Ratio, in 0.5 dB.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanTxInfo  {#WlanTxInfo data-text="WlanTxInfo"}
*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=96)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanTxInfo.tx_flags">
            <td><code>tx_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Transmit flags. These represent boolean options as opposed to enums or other value-based
info which are represented below. Values should be taken from the WLAN_TX_INFO_FLAGS_* enum.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanTxInfo.valid_fields">
            <td><code>valid_fields</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Bitmask indicating which of the following fields are valid in this struct. Reserved flags
must be zero. Values for fields not indicated by a flag may be chosen at the discretion of
the wlanmac driver.</p>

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
        </tr><tr id="WlanTxInfo.channel_bandwidth">
            <td><code>channel_bandwidth</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#ChannelBandwidth'>ChannelBandwidth</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanTxInfo.mcs">
            <td><code>mcs</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The modulation and coding scheme index for this packet. Depends on the PHY format and
channel width.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanTxPacket  {#WlanTxPacket data-text="WlanTxPacket"}
*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=170)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanTxPacket.packet_head">
            <td><code>packet_head</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#EthernetNetbuf'>EthernetNetbuf</a></code>
            </td>
            <td><p>Leading bytes of the packet to transmit. Any 802.11 frame headers must be in the packet_head.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanTxPacket.packet_tail">
            <td><code>packet_tail</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#EthernetNetbuf'>EthernetNetbuf</a>&gt;</code>
            </td>
            <td><p>Trailing bytes of the packet to transmit. May be NULL if all bytes to be transmitted are in
the packet_head. Typically used to transport ethernet frames from a higher layer.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanTxPacket.tail_offset">
            <td><code>tail_offset</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>If packet_tail is not NULL, the offset into the packet tail that should be used before
transmitting. The ethernet_netbuf_t len field will reflect the original packet length without
the offset.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanTxPacket.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#WlanTxInfo'>WlanTxInfo</a></code>
            </td>
            <td><p>Additional data needed to transmit the packet.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanTxStatus  {#WlanTxStatus data-text="WlanTxStatus"}
*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=127)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanTxStatus.tx_status_entry">
            <td><code>tx_status_entry</code></td>
            <td>
                <code>[8]</code>
            </td>
            <td><p>up to 8 different tx_vector for one PPDU frame.
WLAN_TX_VECTOR_IDX_INVALID indicates no more entries.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanTxStatus.peer_addr">
            <td><code>peer_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>Destination mac address, or addr1 in packet header.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanTxStatus.success">
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Outcome of packet transmission. True iff ACK was received from peer.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanTxStatusEntry  {#WlanTxStatusEntry data-text="WlanTxStatusEntry"}
*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=120)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanTxStatusEntry.tx_vector_idx">
            <td><code>tx_vector_idx</code></td>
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
            <td><p>Number of total attempts with this specific tx vector, including successful attempts.
DDK assumes the number of attempts per packet will not exceed 255. (usually &lt;= 8)</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanmacInfo  {#WlanmacInfo data-text="WlanmacInfo"}
*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanmacInfo.mac_addr">
            <td><code>mac_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>MAC address.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanmacInfo.mac_role">
            <td><code>mac_role</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.wlaninfo/'>ddk.hw.wlan.wlaninfo</a>/<a class='link' href='../ddk.hw.wlan.wlaninfo/#WlanInfoMacRole'>WlanInfoMacRole</a></code>
            </td>
            <td><p>MAC role</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanmacInfo.supported_phys">
            <td><code>supported_phys</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.wlaninfo/'>ddk.hw.wlan.wlaninfo</a>/<a class='link' href='../ddk.hw.wlan.wlaninfo/#WlanInfoPhyType'>WlanInfoPhyType</a></code>
            </td>
            <td><p>Bitmask indicating WlanInfoPhyType values supported by the hardware.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanmacInfo.driver_features">
            <td><code>driver_features</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.wlaninfo/'>ddk.hw.wlan.wlaninfo</a>/<a class='link' href='../ddk.hw.wlan.wlaninfo/#WlanInfoDriverFeature'>WlanInfoDriverFeature</a></code>
            </td>
            <td><p>Bitmask indicating enabled WlanInfoDriverFeature values.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanmacInfo.caps">
            <td><code>caps</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.wlaninfo/'>ddk.hw.wlan.wlaninfo</a>/<a class='link' href='../ddk.hw.wlan.wlaninfo/#WlanInfoHardwareCapability'>WlanInfoHardwareCapability</a></code>
            </td>
            <td><p>Bitmask indicating enabled WlanInfoHardwareCapability values.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanmacInfo.bands">
            <td><code>bands</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td><p>Supported bands.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanmacInfo.bands_count">
            <td><code>bands_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### WlanHwScan [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanHwScan}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=207)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanHwScan.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="WlanHwScan.ABORTED">
            <td><code>ABORTED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### WlanHwScanType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanHwScanType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=192)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanHwScanType.ACTIVE">
            <td><code>ACTIVE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanHwScanType.PASSIVE">
            <td><code>PASSIVE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### WlanIndication [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanIndication}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=185)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanIndication.PRE_TBTT">
            <td><code>PRE_TBTT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanIndication.BCN_TX_COMPLETE">
            <td><code>BCN_TX_COMPLETE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="WlanIndication.HW_SCAN_COMPLETE">
            <td><code>HW_SCAN_COMPLETE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="WlanIndication.HW_SCAN_ABORTED">
            <td><code>HW_SCAN_ABORTED</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### WlanProtection [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanProtection}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=137)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanProtection.NONE">
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="WlanProtection.RX">
            <td><code>RX</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanProtection.TX">
            <td><code>TX</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="WlanProtection.RX_TX">
            <td><code>RX_TX</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### WlanRxInfoFlags [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanRxInfoFlags}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=35)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanRxInfoFlags.FCS_INVALID">
            <td><code>FCS_INVALID</code></td>
            <td><code>1</code></td>
            <td><p>The FCS for the received frame was invalid.</p>

</td>
        </tr><tr id="WlanRxInfoFlags.FRAME_BODY_PADDING_4">
            <td><code>FRAME_BODY_PADDING_4</code></td>
            <td><code>2</code></td>
            <td><p>Padding was added after the MAC header to align the frame body to 4 bytes.</p>

</td>
        </tr></table>

### WlanTxInfoFlags [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanTxInfoFlags}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=75)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanTxInfoFlags.PROTECTED">
            <td><code>PROTECTED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanTxInfoFlags.FAVOR_RELIABILITY">
            <td><code>FAVOR_RELIABILITY</code></td>
            <td><code>2</code></td>
            <td><p>For rate control: indicate an important data frame, such as EAPOL, which should be sent
<em>reliably</em> rather than fast, and is exempt from rate probing</p>

</td>
        </tr><tr id="WlanTxInfoFlags.QOS">
            <td><code>QOS</code></td>
            <td><code>4</code></td>
            <td><p>Indicate that this packet should be sent out with QoS header when possible (11n+).</p>

</td>
        </tr></table>

### WlanTxInfoValid [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanTxInfoValid}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlan.mac/mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=85)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanTxInfoValid.DATA_RATE">
            <td><code>DATA_RATE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanTxInfoValid.TX_VECTOR_IDX">
            <td><code>TX_VECTOR_IDX</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="WlanTxInfoValid.PHY">
            <td><code>PHY</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="WlanTxInfoValid.MCS">
            <td><code>MCS</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="WLAN_RSSI_DBM_INVALID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=45">WLAN_RSSI_DBM_INVALID</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>int8</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_RSSI_DBM_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=44">WLAN_RSSI_DBM_MAX</a></td>
            <td>
                    <code>-10</code>
                </td>
                <td><code>int8</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_RSSI_DBM_MIN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=43">WLAN_RSSI_DBM_MIN</a></td>
            <td>
                    <code>-97</code>
                </td>
                <td><code>int8</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_SNR_DBH_INVALID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=49">WLAN_SNR_DBH_INVALID</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>int16</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_SNR_DBH_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=48">WLAN_SNR_DBH_MAX</a></td>
            <td>
                    <code>120</code>
                </td>
                <td><code>int16</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_SNR_DBH_MIN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=47">WLAN_SNR_DBH_MIN</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>int16</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_TX_INFO_VALID_CHAN_WIDTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=94">WLAN_TX_INFO_VALID_CHAN_WIDTH</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_TX_STATUS_MAX_ENTRY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=118">WLAN_TX_STATUS_MAX_ENTRY</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_TX_VECTOR_IDX_INVALID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlan.mac/mac.fidl;l=117">WLAN_TX_VECTOR_IDX_INVALID</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    
</table>



