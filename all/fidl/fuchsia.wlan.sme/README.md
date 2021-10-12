<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.sme



## **PROTOCOLS**

## ApSme {#ApSme}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=256)*



### Start {#ApSme.Start}



#### Request {#ApSme.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#ApConfig'>ApConfig</a></code>
            </td>
        </tr></table>


#### Response {#ApSme.Start_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#StartApResultCode'>StartApResultCode</a></code>
            </td>
        </tr></table>

### Status {#ApSme.Status}



#### Request {#ApSme.Status_Request}
&lt;EMPTY&gt;


#### Response {#ApSme.Status_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#ApStatusResponse'>ApStatusResponse</a></code>
            </td>
        </tr></table>

### Stop {#ApSme.Stop}



#### Request {#ApSme.Stop_Request}
&lt;EMPTY&gt;


#### Response {#ApSme.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#StopApResultCode'>StopApResultCode</a></code>
            </td>
        </tr></table>

## ClientSme {#ClientSme}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=202)*



### Connect {#ClientSme.Connect}



#### Request {#ClientSme.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#ConnectRequest'>ConnectRequest</a></code>
            </td>
        </tr><tr>
            <td><code>txn</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ConnectTransaction'>ConnectTransaction</a>&gt;?</code>
            </td>
        </tr></table>



### Disconnect {#ClientSme.Disconnect}



#### Request {#ClientSme.Disconnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reason</code></td>
            <td>
                <code><a class='link' href='#UserDisconnectReason'>UserDisconnectReason</a></code>
            </td>
        </tr></table>


#### Response {#ClientSme.Disconnect_Response}
&lt;EMPTY&gt;

### Scan {#ClientSme.Scan}



#### Request {#ClientSme.Scan_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#ScanRequest'>ScanRequest</a></code>
            </td>
        </tr><tr>
            <td><code>txn</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ScanTransaction'>ScanTransaction</a>&gt;</code>
            </td>
        </tr></table>



### Status {#ClientSme.Status}



#### Request {#ClientSme.Status_Request}
&lt;EMPTY&gt;


#### Response {#ClientSme.Status_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#ClientStatusResponse'>ClientStatusResponse</a></code>
            </td>
        </tr></table>

### WmmStatus {#ClientSme.WmmStatus}



#### Request {#ClientSme.WmmStatus_Request}
&lt;EMPTY&gt;


#### Response {#ClientSme.WmmStatus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ClientSme_WmmStatus_Result'>ClientSme_WmmStatus_Result</a></code>
            </td>
        </tr></table>

## ConnectTransaction {#ConnectTransaction}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=126)*



### OnChannelSwitched {#ConnectTransaction.OnChannelSwitched}

<p>Give an update of the channel switching.</p>




#### Response {#ConnectTransaction.OnChannelSwitched_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#ChannelSwitchInfo'>ChannelSwitchInfo</a></code>
            </td>
        </tr></table>

### OnConnectResult {#ConnectTransaction.OnConnectResult}

<p>Return the result of the initial connection request or later SME-initiated reconnection.</p>




#### Response {#ConnectTransaction.OnConnectResult_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ConnectResult'>ConnectResult</a></code>
            </td>
        </tr></table>

### OnDisconnect {#ConnectTransaction.OnDisconnect}

<p>Notify that the client has disconnected. If DisconnectInfo indicates that SME is
attempting to reconnect by itself, there's not need for caller to intervene for now.</p>




#### Response {#ConnectTransaction.OnDisconnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#DisconnectInfo'>DisconnectInfo</a></code>
            </td>
        </tr></table>

### OnSignalReport {#ConnectTransaction.OnSignalReport}

<p>Give an update of the latest signal report.</p>




#### Response {#ConnectTransaction.OnSignalReport_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#SignalReportIndication'>SignalReportIndication</a></code>
            </td>
        </tr></table>

## MeshSme {#MeshSme}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=293)*



### GetMeshPathTable {#MeshSme.GetMeshPathTable}



#### Request {#MeshSme.GetMeshPathTable_Request}
&lt;EMPTY&gt;


#### Response {#MeshSme.GetMeshPathTable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#GetMeshPathTableResultCode'>GetMeshPathTableResultCode</a></code>
            </td>
        </tr><tr>
            <td><code>path</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.mesh/'>fuchsia.wlan.mesh</a>/<a class='link' href='../fuchsia.wlan.mesh/#MeshPathTable'>MeshPathTable</a></code>
            </td>
        </tr></table>

### Join {#MeshSme.Join}



#### Request {#MeshSme.Join_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#MeshConfig'>MeshConfig</a></code>
            </td>
        </tr></table>


#### Response {#MeshSme.Join_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#JoinMeshResultCode'>JoinMeshResultCode</a></code>
            </td>
        </tr></table>

### Leave {#MeshSme.Leave}



#### Request {#MeshSme.Leave_Request}
&lt;EMPTY&gt;


#### Response {#MeshSme.Leave_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#LeaveMeshResultCode'>LeaveMeshResultCode</a></code>
            </td>
        </tr></table>

## ScanTransaction {#ScanTransaction}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=84)*



### OnError {#ScanTransaction.OnError}





#### Response {#ScanTransaction.OnError_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#ScanError'>ScanError</a></code>
            </td>
        </tr></table>

### OnFinished {#ScanTransaction.OnFinished}





#### Response {#ScanTransaction.OnFinished_Response}
&lt;EMPTY&gt;

### OnResult {#ScanTransaction.OnResult}





#### Response {#ScanTransaction.OnResult_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>aps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ScanResult'>ScanResult</a>&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### ActiveScanRequest  {#ActiveScanRequest data-text="ActiveScanRequest"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=102)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ActiveScanRequest.ssids">
            <td><code>ssids</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;[16]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ActiveScanRequest.channels">
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;uint8&gt;[500]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Ap  {#Ap data-text="Ap"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=246)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ap.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Ap.channel">
            <td><code>channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Ap.num_clients">
            <td><code>num_clients</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ApConfig  {#ApConfig data-text="ApConfig"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=222)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ApConfig.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ApConfig.password">
            <td><code>password</code></td>
            <td>
                <code>vector&lt;uint8&gt;[64]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ApConfig.radio_cfg">
            <td><code>radio_cfg</code></td>
            <td>
                <code><a class='link' href='#RadioConfig'>RadioConfig</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ApStatusResponse  {#ApStatusResponse data-text="ApStatusResponse"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=252)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ApStatusResponse.running_ap">
            <td><code>running_ap</code></td>
            <td>
                <code><a class='link' href='#Ap'>Ap</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ClientSme_WmmStatus_Response  {#ClientSme_WmmStatus_Response data-text="ClientSme_WmmStatus_Response"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=217)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ClientSme_WmmStatus_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#WmmStatusResponse'>WmmStatusResponse</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ConnectRequest  {#ConnectRequest data-text="ConnectRequest"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=173)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ConnectRequest.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ConnectRequest.bss_description">
            <td><code>bss_description</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#BssDescription'>BssDescription</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ConnectRequest.multiple_bss_candidates">
            <td><code>multiple_bss_candidates</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Informs SME whether multiple candidates were available, for metrics.</p>

</td>
            <td>No default</td>
        </tr><tr id="ConnectRequest.credential">
            <td><code>credential</code></td>
            <td>
                <code><a class='link' href='#Credential'>Credential</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ConnectRequest.radio_cfg">
            <td><code>radio_cfg</code></td>
            <td>
                <code><a class='link' href='#RadioConfig'>RadioConfig</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ConnectRequest.deprecated_scan_type">
            <td><code>deprecated_scan_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#ScanType'>ScanType</a></code>
            </td>
            <td><p>Deprecated. SME makes internal decision on whether to perform a passive or active
scan during connect. Setting this field will not affect anything for FullMAC, but
currently SoftMAC still honor this argument.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ConnectResult  {#ConnectResult data-text="ConnectResult"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=109)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ConnectResult.code">
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#StatusCode'>StatusCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ConnectResult.is_credential_rejected">
            <td><code>is_credential_rejected</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p><code>is_credential_rejected</code> is true if connect failure is likely due to wrong credential.
Policy uses this to determine whether to retry with the same password.</p>

</td>
            <td>No default</td>
        </tr><tr id="ConnectResult.is_reconnect">
            <td><code>is_reconnect</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If <code>is_reconnect</code> is false, the result comes from the initial connection request.
If it's true, the result comes from an SME-initiated reconnection.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### DisconnectCause  {#DisconnectCause data-text="DisconnectCause"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=47)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisconnectCause.mlme_event_name">
            <td><code>mlme_event_name</code></td>
            <td>
                <code><a class='link' href='#DisconnectMlmeEventName'>DisconnectMlmeEventName</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisconnectCause.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ReasonCode'>ReasonCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DisconnectInfo  {#DisconnectInfo data-text="DisconnectInfo"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=119)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisconnectInfo.is_sme_reconnecting">
            <td><code>is_sme_reconnecting</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether SME is attempting to reconnect by itself</p>

</td>
            <td>No default</td>
        </tr><tr id="DisconnectInfo.disconnect_source">
            <td><code>disconnect_source</code></td>
            <td>
                <code><a class='link' href='#DisconnectSource'>DisconnectSource</a></code>
            </td>
            <td><p>Where the disconnect originated and associated reason</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Empty  {#Empty data-text="Empty"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=159)*

<p>Empty struct used as credential value for open networks.</p>



&lt;EMPTY&gt;

### MeshConfig  {#MeshConfig data-text="MeshConfig"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=270)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshConfig.mesh_id">
            <td><code>mesh_id</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshConfig.channel">
            <td><code>channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PassiveScanRequest  {#PassiveScanRequest data-text="PassiveScanRequest"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=100)*




&lt;EMPTY&gt;

### RadioConfig  {#RadioConfig data-text="RadioConfig"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=149)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioConfig.override_phy">
            <td><code>override_phy</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RadioConfig.phy">
            <td><code>phy</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#PHY'>PHY</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RadioConfig.override_channel_bandwidth">
            <td><code>override_channel_bandwidth</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RadioConfig.channel_bandwidth">
            <td><code>channel_bandwidth</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#ChannelBandwidth'>ChannelBandwidth</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RadioConfig.override_primary_channel">
            <td><code>override_primary_channel</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RadioConfig.primary_channel">
            <td><code>primary_channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ScanError  {#ScanError data-text="ScanError"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=79)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ScanError.code">
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#ScanErrorCode'>ScanErrorCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanError.message">
            <td><code>message</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ScanResult  {#ScanResult data-text="ScanResult"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=63)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ScanResult.compatible">
            <td><code>compatible</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanResult.timestamp_nanos">
            <td><code>timestamp_nanos</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanResult.bss_description">
            <td><code>bss_description</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#BssDescription'>BssDescription</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ServingApInfo  {#ServingApInfo data-text="ServingApInfo"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=187)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ServingApInfo.bssid">
            <td><code>bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ServingApInfo.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ServingApInfo.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ServingApInfo.snr_db">
            <td><code>snr_db</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ServingApInfo.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanChannel'>WlanChannel</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ServingApInfo.protection">
            <td><code>protection</code></td>
            <td>
                <code><a class='link' href='#Protection'>Protection</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### DisconnectMlmeEventName [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DisconnectMlmeEventName}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=52)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DisconnectMlmeEventName.DEAUTHENTICATE_INDICATION">
            <td><code>DEAUTHENTICATE_INDICATION</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="DisconnectMlmeEventName.DISASSOCIATE_INDICATION">
            <td><code>DISASSOCIATE_INDICATION</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### GetMeshPathTableResultCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#GetMeshPathTableResultCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=288)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="GetMeshPathTableResultCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="GetMeshPathTableResultCode.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### JoinMeshResultCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#JoinMeshResultCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=275)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="JoinMeshResultCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="JoinMeshResultCode.CANCELED">
            <td><code>CANCELED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="JoinMeshResultCode.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="JoinMeshResultCode.INVALID_ARGUMENTS">
            <td><code>INVALID_ARGUMENTS</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="JoinMeshResultCode.DFS_UNSUPPORTED">
            <td><code>DFS_UNSUPPORTED</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### LeaveMeshResultCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#LeaveMeshResultCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=283)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LeaveMeshResultCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="LeaveMeshResultCode.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### Protection [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Protection}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=13)*

<p>Security protection which should mirror the Protection enum defined in wlan lib common</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Protection.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Protection.OPEN">
            <td><code>OPEN</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Protection.WEP">
            <td><code>WEP</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Protection.WPA1">
            <td><code>WPA1</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="Protection.WPA1_WPA2_PERSONAL_TKIP_ONLY">
            <td><code>WPA1_WPA2_PERSONAL_TKIP_ONLY</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="Protection.WPA2_PERSONAL_TKIP_ONLY">
            <td><code>WPA2_PERSONAL_TKIP_ONLY</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="Protection.WPA1_WPA2_PERSONAL">
            <td><code>WPA1_WPA2_PERSONAL</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="Protection.WPA2_PERSONAL">
            <td><code>WPA2_PERSONAL</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="Protection.WPA2_WPA3_PERSONAL">
            <td><code>WPA2_WPA3_PERSONAL</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="Protection.WPA3_PERSONAL">
            <td><code>WPA3_PERSONAL</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="Protection.WPA2_ENTERPRISE">
            <td><code>WPA2_ENTERPRISE</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="Protection.WPA3_ENTERPRISE">
            <td><code>WPA3_ENTERPRISE</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr></table>

### ScanErrorCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ScanErrorCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=71)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ScanErrorCode.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ScanErrorCode.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ScanErrorCode.INTERNAL_MLME_ERROR">
            <td><code>INTERNAL_MLME_ERROR</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ScanErrorCode.SHOULD_WAIT">
            <td><code>SHOULD_WAIT</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ScanErrorCode.CANCELED_BY_DRIVER_OR_FIRMWARE">
            <td><code>CANCELED_BY_DRIVER_OR_FIRMWARE</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>

### StartApResultCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StartApResultCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=228)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StartApResultCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="StartApResultCode.ALREADY_STARTED">
            <td><code>ALREADY_STARTED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="StartApResultCode.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="StartApResultCode.CANCELED">
            <td><code>CANCELED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="StartApResultCode.TIMED_OUT">
            <td><code>TIMED_OUT</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="StartApResultCode.PREVIOUS_START_IN_PROGRESS">
            <td><code>PREVIOUS_START_IN_PROGRESS</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="StartApResultCode.INVALID_ARGUMENTS">
            <td><code>INVALID_ARGUMENTS</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="StartApResultCode.DFS_UNSUPPORTED">
            <td><code>DFS_UNSUPPORTED</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr></table>

### StopApResultCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StopApResultCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=240)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StopApResultCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="StopApResultCode.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="StopApResultCode.TIMED_OUT">
            <td><code>TIMED_OUT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### UserDisconnectReason [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#UserDisconnectReason}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=28)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UserDisconnectReason.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.FAILED_TO_CONNECT">
            <td><code>FAILED_TO_CONNECT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.FIDL_CONNECT_REQUEST">
            <td><code>FIDL_CONNECT_REQUEST</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.FIDL_STOP_CLIENT_CONNECTIONS_REQUEST">
            <td><code>FIDL_STOP_CLIENT_CONNECTIONS_REQUEST</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.PROACTIVE_NETWORK_SWITCH">
            <td><code>PROACTIVE_NETWORK_SWITCH</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.DISCONNECT_DETECTED_FROM_SME">
            <td><code>DISCONNECT_DETECTED_FROM_SME</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.REGULATORY_REGION_CHANGE">
            <td><code>REGULATORY_REGION_CHANGE</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.STARTUP">
            <td><code>STARTUP</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.NETWORK_UNSAVED">
            <td><code>NETWORK_UNSAVED</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.NETWORK_CONFIG_UPDATED">
            <td><code>NETWORK_CONFIG_UPDATED</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.WLANSTACK_UNIT_TESTING">
            <td><code>WLANSTACK_UNIT_TESTING</code></td>
            <td><code>124</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.WLAN_SME_UNIT_TESTING">
            <td><code>WLAN_SME_UNIT_TESTING</code></td>
            <td><code>125</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.WLAN_SERVICE_UTIL_TESTING">
            <td><code>WLAN_SERVICE_UTIL_TESTING</code></td>
            <td><code>126</code></td>
            <td>
</td>
        </tr><tr id="UserDisconnectReason.WLAN_DEV_TOOL">
            <td><code>WLAN_DEV_TOOL</code></td>
            <td><code>127</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### ClientSme_WmmStatus_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ClientSme_WmmStatus_Result data-text="ClientSme_WmmStatus_Result"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=217)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ClientSme_WmmStatus_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ClientSme_WmmStatus_Response'>ClientSme_WmmStatus_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ClientSme_WmmStatus_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr></table>

### ClientStatusResponse [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ClientStatusResponse data-text="ClientStatusResponse"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=196)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ClientStatusResponse.connected">
            <td>1</td>
            <td><code>connected</code></td>
            <td>
                <code><a class='link' href='#ServingApInfo'>ServingApInfo</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ClientStatusResponse.connecting">
            <td>2</td>
            <td><code>connecting</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ClientStatusResponse.idle">
            <td>3</td>
            <td><code>idle</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Credential [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Credential data-text="Credential"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=162)*

<p>Information required to connect to a protected network.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Credential.none">
            <td>1</td>
            <td><code>none</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>The network does not use credentials (open networks).</p>

</td>
        </tr><tr id="Credential.password">
            <td>2</td>
            <td><code>password</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Plaintext password (handled as binary data).</p>

</td>
        </tr><tr id="Credential.psk">
            <td>3</td>
            <td><code>psk</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Hash representation of the network passphrase (handled as binary data).</p>

</td>
        </tr></table>

### DisconnectSource [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DisconnectSource data-text="DisconnectSource"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=57)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DisconnectSource.ap">
            <td>1</td>
            <td><code>ap</code></td>
            <td>
                <code><a class='link' href='#DisconnectCause'>DisconnectCause</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DisconnectSource.user">
            <td>2</td>
            <td><code>user</code></td>
            <td>
                <code><a class='link' href='#UserDisconnectReason'>UserDisconnectReason</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DisconnectSource.mlme">
            <td>3</td>
            <td><code>mlme</code></td>
            <td>
                <code><a class='link' href='#DisconnectCause'>DisconnectCause</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ScanRequest [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ScanRequest data-text="ScanRequest"}
*Defined in [fuchsia.wlan.sme/sme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.sme/sme.fidl;l=95)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ScanRequest.active">
            <td>1</td>
            <td><code>active</code></td>
            <td>
                <code><a class='link' href='#ActiveScanRequest'>ActiveScanRequest</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ScanRequest.passive">
            <td>2</td>
            <td><code>passive</code></td>
            <td>
                <code><a class='link' href='#PassiveScanRequest'>PassiveScanRequest</a></code>
            </td>
            <td>
</td>
        </tr></table>







