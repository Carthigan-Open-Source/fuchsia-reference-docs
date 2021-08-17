<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.mlme



## **PROTOCOLS**

## Connector {#Connector}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=745)*

<p>This protocol is used to connect to the interface's underlying MLME.</p>


### Connect {#Connector.Connect}



#### Request {#Connector.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#MLME'>MLME</a>&gt;</code>
            </td>
        </tr></table>



## MLME {#MLME}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=513)*



### AssociateConf {#MLME.AssociateConf}





#### Response {#MLME.AssociateConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#AssociateConfirm'>AssociateConfirm</a></code>
            </td>
        </tr></table>

### AssociateInd {#MLME.AssociateInd}





#### Response {#MLME.AssociateInd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#AssociateIndication'>AssociateIndication</a></code>
            </td>
        </tr></table>

### AssociateReq {#MLME.AssociateReq}



#### Request {#MLME.AssociateReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#AssociateRequest'>AssociateRequest</a></code>
            </td>
        </tr></table>



### AssociateResp {#MLME.AssociateResp}



#### Request {#MLME.AssociateResp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#AssociateResponse'>AssociateResponse</a></code>
            </td>
        </tr></table>



### AuthenticateConf {#MLME.AuthenticateConf}





#### Response {#MLME.AuthenticateConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#AuthenticateConfirm'>AuthenticateConfirm</a></code>
            </td>
        </tr></table>

### AuthenticateInd {#MLME.AuthenticateInd}





#### Response {#MLME.AuthenticateInd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#AuthenticateIndication'>AuthenticateIndication</a></code>
            </td>
        </tr></table>

### AuthenticateReq {#MLME.AuthenticateReq}



#### Request {#MLME.AuthenticateReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#AuthenticateRequest'>AuthenticateRequest</a></code>
            </td>
        </tr></table>



### AuthenticateResp {#MLME.AuthenticateResp}



#### Request {#MLME.AuthenticateResp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#AuthenticateResponse'>AuthenticateResponse</a></code>
            </td>
        </tr></table>



### DeauthenticateConf {#MLME.DeauthenticateConf}





#### Response {#MLME.DeauthenticateConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#DeauthenticateConfirm'>DeauthenticateConfirm</a></code>
            </td>
        </tr></table>

### DeauthenticateInd {#MLME.DeauthenticateInd}





#### Response {#MLME.DeauthenticateInd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#DeauthenticateIndication'>DeauthenticateIndication</a></code>
            </td>
        </tr></table>

### DeauthenticateReq {#MLME.DeauthenticateReq}



#### Request {#MLME.DeauthenticateReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#DeauthenticateRequest'>DeauthenticateRequest</a></code>
            </td>
        </tr></table>



### DeleteKeysReq {#MLME.DeleteKeysReq}



#### Request {#MLME.DeleteKeysReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#DeleteKeysRequest'>DeleteKeysRequest</a></code>
            </td>
        </tr></table>



### DisassociateConf {#MLME.DisassociateConf}





#### Response {#MLME.DisassociateConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#DisassociateConfirm'>DisassociateConfirm</a></code>
            </td>
        </tr></table>

### DisassociateInd {#MLME.DisassociateInd}





#### Response {#MLME.DisassociateInd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#DisassociateIndication'>DisassociateIndication</a></code>
            </td>
        </tr></table>

### DisassociateReq {#MLME.DisassociateReq}



#### Request {#MLME.DisassociateReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#DisassociateRequest'>DisassociateRequest</a></code>
            </td>
        </tr></table>



### EapolConf {#MLME.EapolConf}





#### Response {#MLME.EapolConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#EapolConfirm'>EapolConfirm</a></code>
            </td>
        </tr></table>

### EapolInd {#MLME.EapolInd}





#### Response {#MLME.EapolInd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#EapolIndication'>EapolIndication</a></code>
            </td>
        </tr></table>

### EapolReq {#MLME.EapolReq}



#### Request {#MLME.EapolReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#EapolRequest'>EapolRequest</a></code>
            </td>
        </tr></table>



### FinalizeAssociationReq {#MLME.FinalizeAssociationReq}



#### Request {#MLME.FinalizeAssociationReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>negotiated_capabilities</code></td>
            <td>
                <code><a class='link' href='#NegotiatedCapabilities'>NegotiatedCapabilities</a></code>
            </td>
        </tr></table>



### GetMeshPathTableReq {#MLME.GetMeshPathTableReq}



#### Request {#MLME.GetMeshPathTableReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#GetMeshPathTableRequest'>GetMeshPathTableRequest</a></code>
            </td>
        </tr></table>


#### Response {#MLME.GetMeshPathTableReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.mesh/'>fuchsia.wlan.mesh</a>/<a class='link' href='../fuchsia.wlan.mesh/#MeshPathTable'>MeshPathTable</a></code>
            </td>
        </tr></table>

### GetMinstrelStats {#MLME.GetMinstrelStats}



#### Request {#MLME.GetMinstrelStats_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#MinstrelStatsRequest'>MinstrelStatsRequest</a></code>
            </td>
        </tr></table>


#### Response {#MLME.GetMinstrelStats_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#MinstrelStatsResponse'>MinstrelStatsResponse</a></code>
            </td>
        </tr></table>

### IncomingMpConfirmAction {#MLME.IncomingMpConfirmAction}





#### Response {#MLME.IncomingMpConfirmAction_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringConfirmAction'>MeshPeeringConfirmAction</a></code>
            </td>
        </tr></table>

### IncomingMpOpenAction {#MLME.IncomingMpOpenAction}





#### Response {#MLME.IncomingMpOpenAction_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringOpenAction'>MeshPeeringOpenAction</a></code>
            </td>
        </tr></table>

### JoinConf {#MLME.JoinConf}





#### Response {#MLME.JoinConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#JoinConfirm'>JoinConfirm</a></code>
            </td>
        </tr></table>

### JoinReq {#MLME.JoinReq}



#### Request {#MLME.JoinReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#JoinRequest'>JoinRequest</a></code>
            </td>
        </tr></table>



### ListMinstrelPeers {#MLME.ListMinstrelPeers}



#### Request {#MLME.ListMinstrelPeers_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#MLME.ListMinstrelPeers_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#MinstrelListResponse'>MinstrelListResponse</a></code>
            </td>
        </tr></table>

### MeshPeeringEstablished {#MLME.MeshPeeringEstablished}



#### Request {#MLME.MeshPeeringEstablished_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peering</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringParams'>MeshPeeringParams</a></code>
            </td>
        </tr></table>



### OnChannelSwitched {#MLME.OnChannelSwitched}





#### Response {#MLME.OnChannelSwitched_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ChannelSwitchInfo'>ChannelSwitchInfo</a></code>
            </td>
        </tr></table>

### OnPmkAvailable {#MLME.OnPmkAvailable}





#### Response {#MLME.OnPmkAvailable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#PmkInfo'>PmkInfo</a></code>
            </td>
        </tr></table>

### OnSaeFrameRx {#MLME.OnSaeFrameRx}





#### Response {#MLME.OnSaeFrameRx_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#SaeFrame'>SaeFrame</a></code>
            </td>
        </tr></table>

### OnSaeHandshakeInd {#MLME.OnSaeHandshakeInd}





#### Response {#MLME.OnSaeHandshakeInd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#SaeHandshakeIndication'>SaeHandshakeIndication</a></code>
            </td>
        </tr></table>

### OnScanEnd {#MLME.OnScanEnd}





#### Response {#MLME.OnScanEnd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>end</code></td>
            <td>
                <code><a class='link' href='#ScanEnd'>ScanEnd</a></code>
            </td>
        </tr></table>

### OnScanResult {#MLME.OnScanResult}





#### Response {#MLME.OnScanResult_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ScanResult'>ScanResult</a></code>
            </td>
        </tr></table>

### OnWmmStatusResp {#MLME.OnWmmStatusResp}





#### Response {#MLME.OnWmmStatusResp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#WmmStatusResponse'>WmmStatusResponse</a></code>
            </td>
        </tr></table>

### QueryDeviceInfo {#MLME.QueryDeviceInfo}



#### Request {#MLME.QueryDeviceInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#MLME.QueryDeviceInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#DeviceInfo'>DeviceInfo</a></code>
            </td>
        </tr></table>

### RelayCapturedFrame {#MLME.RelayCapturedFrame}





#### Response {#MLME.RelayCapturedFrame_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#CapturedFrameResult'>CapturedFrameResult</a></code>
            </td>
        </tr></table>

### ResetReq {#MLME.ResetReq}



#### Request {#MLME.ResetReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#ResetRequest'>ResetRequest</a></code>
            </td>
        </tr></table>



### SaeFrameTx {#MLME.SaeFrameTx}



#### Request {#MLME.SaeFrameTx_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#SaeFrame'>SaeFrame</a></code>
            </td>
        </tr></table>



### SaeHandshakeResp {#MLME.SaeHandshakeResp}



#### Request {#MLME.SaeHandshakeResp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#SaeHandshakeResponse'>SaeHandshakeResponse</a></code>
            </td>
        </tr></table>



### SendMpConfirmAction {#MLME.SendMpConfirmAction}



#### Request {#MLME.SendMpConfirmAction_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringConfirmAction'>MeshPeeringConfirmAction</a></code>
            </td>
        </tr></table>



### SendMpOpenAction {#MLME.SendMpOpenAction}



#### Request {#MLME.SendMpOpenAction_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringOpenAction'>MeshPeeringOpenAction</a></code>
            </td>
        </tr></table>



### SetControlledPort {#MLME.SetControlledPort}



#### Request {#MLME.SetControlledPort_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#SetControlledPortRequest'>SetControlledPortRequest</a></code>
            </td>
        </tr></table>



### SetKeysReq {#MLME.SetKeysReq}



#### Request {#MLME.SetKeysReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#SetKeysRequest'>SetKeysRequest</a></code>
            </td>
        </tr></table>



### SignalReport {#MLME.SignalReport}





#### Response {#MLME.SignalReport_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#SignalReportIndication'>SignalReportIndication</a></code>
            </td>
        </tr></table>

### StartCaptureFrames {#MLME.StartCaptureFrames}



#### Request {#MLME.StartCaptureFrames_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#StartCaptureFramesRequest'>StartCaptureFramesRequest</a></code>
            </td>
        </tr></table>


#### Response {#MLME.StartCaptureFrames_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#StartCaptureFramesResponse'>StartCaptureFramesResponse</a></code>
            </td>
        </tr></table>

### StartConf {#MLME.StartConf}





#### Response {#MLME.StartConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#StartConfirm'>StartConfirm</a></code>
            </td>
        </tr></table>

### StartReq {#MLME.StartReq}



#### Request {#MLME.StartReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#StartRequest'>StartRequest</a></code>
            </td>
        </tr></table>



### StartScan {#MLME.StartScan}



#### Request {#MLME.StartScan_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#ScanRequest'>ScanRequest</a></code>
            </td>
        </tr></table>



### StatsQueryReq {#MLME.StatsQueryReq}



#### Request {#MLME.StatsQueryReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### StatsQueryResp {#MLME.StatsQueryResp}





#### Response {#MLME.StatsQueryResp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#StatsQueryResponse'>StatsQueryResponse</a></code>
            </td>
        </tr></table>

### StopCaptureFrames {#MLME.StopCaptureFrames}



#### Request {#MLME.StopCaptureFrames_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### StopConf {#MLME.StopConf}





#### Response {#MLME.StopConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#StopConfirm'>StopConfirm</a></code>
            </td>
        </tr></table>

### StopReq {#MLME.StopReq}



#### Request {#MLME.StopReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#StopRequest'>StopRequest</a></code>
            </td>
        </tr></table>



### WmmStatusReq {#MLME.WmmStatusReq}



#### Request {#MLME.WmmStatusReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>





## **STRUCTS**

### AssociateConfirm  {#AssociateConfirm data-text="AssociateConfirm"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=230)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AssociateConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#AssociateResultCode'>AssociateResultCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateConfirm.association_id">
            <td><code>association_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateConfirm.capability_info">
            <td><code>capability_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateConfirm.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateConfirm.wmm_param">
            <td><code>wmm_param</code></td>
            <td>
                <code><a class='link' href='#WmmParameter'>WmmParameter</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateConfirm.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateConfirm.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AssociateIndication  {#AssociateIndication data-text="AssociateIndication"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=248)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AssociateIndication.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateIndication.capability_info">
            <td><code>capability_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateIndication.listen_interval">
            <td><code>listen_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateIndication.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateIndication.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateIndication.rsne">
            <td><code>rsne</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AssociateRequest  {#AssociateRequest data-text="AssociateRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=201)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AssociateRequest.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.capability_info">
            <td><code>capability_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.qos_capable">
            <td><code>qos_capable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.qos_info">
            <td><code>qos_info</code></td>
            <td>
                <code><a class='link' href='#QosInfo'>QosInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.rsne">
            <td><code>rsne</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.vendor_ies">
            <td><code>vendor_ies</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AssociateResponse  {#AssociateResponse data-text="AssociateResponse"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=262)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AssociateResponse.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateResponse.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#AssociateResultCode'>AssociateResultCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateResponse.association_id">
            <td><code>association_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateResponse.capability_info">
            <td><code>capability_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AssociateResponse.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AuthenticateConfirm  {#AuthenticateConfirm data-text="AuthenticateConfirm"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=148)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthenticateConfirm.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AuthenticateConfirm.auth_type">
            <td><code>auth_type</code></td>
            <td>
                <code><a class='link' href='#AuthenticationTypes'>AuthenticationTypes</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AuthenticateConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#AuthenticateResultCode'>AuthenticateResultCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AuthenticateIndication  {#AuthenticateIndication data-text="AuthenticateIndication"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=158)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthenticateIndication.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AuthenticateIndication.auth_type">
            <td><code>auth_type</code></td>
            <td>
                <code><a class='link' href='#AuthenticationTypes'>AuthenticationTypes</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AuthenticateRequest  {#AuthenticateRequest data-text="AuthenticateRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=126)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthenticateRequest.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AuthenticateRequest.auth_type">
            <td><code>auth_type</code></td>
            <td>
                <code><a class='link' href='#AuthenticationTypes'>AuthenticationTypes</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AuthenticateRequest.auth_failure_timeout">
            <td><code>auth_failure_timeout</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AuthenticateRequest.sae_password">
            <td><code>sae_password</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AuthenticateResponse  {#AuthenticateResponse data-text="AuthenticateResponse"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=167)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthenticateResponse.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AuthenticateResponse.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#AuthenticateResultCode'>AuthenticateResultCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BandCapabilities  {#BandCapabilities data-text="BandCapabilities"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=39)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BandCapabilities.band_id">
            <td><code>band_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#Band'>Band</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandCapabilities.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandCapabilities.base_frequency">
            <td><code>base_frequency</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandCapabilities.channels">
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandCapabilities.capability_info">
            <td><code>capability_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandCapabilities.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BandCapabilities.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CapturedFrameResult  {#CapturedFrameResult data-text="CapturedFrameResult"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=121)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CapturedFrameResult.frame">
            <td><code>frame</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ChannelSwitchInfo  {#ChannelSwitchInfo data-text="ChannelSwitchInfo"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=128)*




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

### Country  {#Country data-text="Country"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=320)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Country.alpha2">
            <td><code>alpha2</code></td>
            <td>
                <code>uint8[2]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Country.suffix">
            <td><code>suffix</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeauthenticateConfirm  {#DeauthenticateConfirm data-text="DeauthenticateConfirm"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=184)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeauthenticateConfirm.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeauthenticateIndication  {#DeauthenticateIndication data-text="DeauthenticateIndication"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=190)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeauthenticateIndication.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeauthenticateIndication.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ReasonCode'>ReasonCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeauthenticateIndication.locally_initiated">
            <td><code>locally_initiated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>locally_initiated is true if deauth is initiated from the device,
and is false if it's initiated remotely (e.g. due to deauth frame)</p>

</td>
            <td>No default</td>
        </tr>
</table>

### DeauthenticateRequest  {#DeauthenticateRequest data-text="DeauthenticateRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=176)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeauthenticateRequest.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeauthenticateRequest.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ReasonCode'>ReasonCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeleteKeyDescriptor  {#DeleteKeyDescriptor data-text="DeleteKeyDescriptor"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=429)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeleteKeyDescriptor.key_id">
            <td><code>key_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeleteKeyDescriptor.key_type">
            <td><code>key_type</code></td>
            <td>
                <code><a class='link' href='#KeyType'>KeyType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeleteKeyDescriptor.address">
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeleteKeysRequest  {#DeleteKeysRequest data-text="DeleteKeysRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=435)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeleteKeysRequest.keylist">
            <td><code>keylist</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeleteKeyDescriptor'>DeleteKeyDescriptor</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeviceInfo  {#DeviceInfo data-text="DeviceInfo"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=50)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceInfo.mac_addr">
            <td><code>mac_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceInfo.role">
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='#MacRole'>MacRole</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceInfo.bands">
            <td><code>bands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BandCapabilities'>BandCapabilities</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceInfo.driver_features">
            <td><code>driver_features</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#DriverFeature'>DriverFeature</a>&gt;[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceInfo.qos_capable">
            <td><code>qos_capable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DisassociateConfirm  {#DisassociateConfirm data-text="DisassociateConfirm"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=289)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisassociateConfirm.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DisassociateIndication  {#DisassociateIndication data-text="DisassociateIndication"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=295)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisassociateIndication.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisassociateIndication.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ReasonCode'>ReasonCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisassociateIndication.locally_initiated">
            <td><code>locally_initiated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>locally_initiated is true if diassoc is initiated from the device,
and is false if it's initiated remotely (e.g. due to disassoc frame)</p>

</td>
            <td>No default</td>
        </tr>
</table>

### DisassociateRequest  {#DisassociateRequest data-text="DisassociateRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=281)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisassociateRequest.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DisassociateRequest.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ReasonCode'>ReasonCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### EapolConfirm  {#EapolConfirm data-text="EapolConfirm"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=455)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EapolConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#EapolResultCode'>EapolResultCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EapolConfirm.dst_addr">
            <td><code>dst_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>This value corresponds to the dst_addr in the EapolRequest we're confirming.
IEEE 802.11-2016 does not include this field, but we need it to disambiguate
if multiple EAPoL handshakes are ongoing.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### EapolIndication  {#EapolIndication data-text="EapolIndication"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=25)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EapolIndication.src_addr">
            <td><code>src_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EapolIndication.dst_addr">
            <td><code>dst_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EapolIndication.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### EapolRequest  {#EapolRequest data-text="EapolRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=441)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EapolRequest.src_addr">
            <td><code>src_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EapolRequest.dst_addr">
            <td><code>dst_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EapolRequest.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### GetMeshPathTableRequest  {#GetMeshPathTableRequest data-text="GetMeshPathTableRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=507)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GetMeshPathTableRequest.dummy">
            <td><code>dummy</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### JoinConfirm  {#JoinConfirm data-text="JoinConfirm"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=112)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="JoinConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#JoinResultCode'>JoinResultCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### JoinRequest  {#JoinRequest data-text="JoinRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=86)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="JoinRequest.selected_bss">
            <td><code>selected_bss</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#BssDescription'>BssDescription</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="JoinRequest.join_failure_timeout">
            <td><code>join_failure_timeout</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="JoinRequest.nav_sync_delay">
            <td><code>nav_sync_delay</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="JoinRequest.op_rates">
            <td><code>op_rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="JoinRequest.phy">
            <td><code>phy</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#PHY'>PHY</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="JoinRequest.channel_bandwidth">
            <td><code>channel_bandwidth</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#ChannelBandwidth'>ChannelBandwidth</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MeshConfiguration  {#MeshConfiguration data-text="MeshConfiguration"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=464)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshConfiguration.active_path_sel_proto_id">
            <td><code>active_path_sel_proto_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshConfiguration.active_path_sel_metric_id">
            <td><code>active_path_sel_metric_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshConfiguration.congest_ctrl_method_id">
            <td><code>congest_ctrl_method_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshConfiguration.sync_method_id">
            <td><code>sync_method_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshConfiguration.auth_proto_id">
            <td><code>auth_proto_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshConfiguration.mesh_formation_info">
            <td><code>mesh_formation_info</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshConfiguration.mesh_capability">
            <td><code>mesh_capability</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MeshPeeringCommon  {#MeshPeeringCommon data-text="MeshPeeringCommon"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=475)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshPeeringCommon.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.protocol_id">
            <td><code>protocol_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.local_link_id">
            <td><code>local_link_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.mesh_id">
            <td><code>mesh_id</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.mesh_config">
            <td><code>mesh_config</code></td>
            <td>
                <code><a class='link' href='#MeshConfiguration'>MeshConfiguration</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.ht_op">
            <td><code>ht_op</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#HtOperation'>HtOperation</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.vht_op">
            <td><code>vht_op</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#VhtOperation'>VhtOperation</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MeshPeeringConfirmAction  {#MeshPeeringConfirmAction data-text="MeshPeeringConfirmAction"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=494)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshPeeringConfirmAction.common">
            <td><code>common</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringCommon'>MeshPeeringCommon</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringConfirmAction.aid">
            <td><code>aid</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringConfirmAction.peer_link_id">
            <td><code>peer_link_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MeshPeeringOpenAction  {#MeshPeeringOpenAction data-text="MeshPeeringOpenAction"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=489)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshPeeringOpenAction.common">
            <td><code>common</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringCommon'>MeshPeeringCommon</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MeshPeeringParams  {#MeshPeeringParams data-text="MeshPeeringParams"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=500)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshPeeringParams.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringParams.local_aid">
            <td><code>local_aid</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPeeringParams.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MinstrelListResponse  {#MinstrelListResponse data-text="MinstrelListResponse"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=64)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MinstrelListResponse.peers">
            <td><code>peers</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.minstrel/'>fuchsia.wlan.minstrel</a>/<a class='link' href='../fuchsia.wlan.minstrel/#Peers'>Peers</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MinstrelStatsRequest  {#MinstrelStatsRequest data-text="MinstrelStatsRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=68)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MinstrelStatsRequest.mac_addr">
            <td><code>mac_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MinstrelStatsResponse  {#MinstrelStatsResponse data-text="MinstrelStatsResponse"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=72)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MinstrelStatsResponse.peer">
            <td><code>peer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.minstrel/'>fuchsia.wlan.minstrel</a>/<a class='link' href='../fuchsia.wlan.minstrel/#Peer'>Peer</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### NegotiatedCapabilities  {#NegotiatedCapabilities data-text="NegotiatedCapabilities"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=136)*

<p>Non-IEEE custom structure to inform a SoftMAC device about the association negotiation outcome.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NegotiatedCapabilities.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanChannel'>WlanChannel</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NegotiatedCapabilities.capability_info">
            <td><code>capability_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NegotiatedCapabilities.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NegotiatedCapabilities.wmm_param">
            <td><code>wmm_param</code></td>
            <td>
                <code><a class='link' href='#WmmParameter'>WmmParameter</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NegotiatedCapabilities.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NegotiatedCapabilities.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PmkInfo  {#PmkInfo data-text="PmkInfo"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=145)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PmkInfo.pmk">
            <td><code>pmk</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PmkInfo.pmkid">
            <td><code>pmkid</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ResetRequest  {#ResetRequest data-text="ResetRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=306)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ResetRequest.sta_address">
            <td><code>sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ResetRequest.set_default_mib">
            <td><code>set_default_mib</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SaeFrame  {#SaeFrame data-text="SaeFrame"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=159)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SaeFrame.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SaeFrame.status_code">
            <td><code>status_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#StatusCode'>StatusCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SaeFrame.seq_num">
            <td><code>seq_num</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SaeFrame.sae_fields">
            <td><code>sae_fields</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SaeHandshakeIndication  {#SaeHandshakeIndication data-text="SaeHandshakeIndication"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=150)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SaeHandshakeIndication.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SaeHandshakeResponse  {#SaeHandshakeResponse data-text="SaeHandshakeResponse"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=154)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SaeHandshakeResponse.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SaeHandshakeResponse.status_code">
            <td><code>status_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#StatusCode'>StatusCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ScanEnd  {#ScanEnd data-text="ScanEnd"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=79)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ScanEnd.txn_id">
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanEnd.code">
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#ScanResultCode'>ScanResultCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ScanRequest  {#ScanRequest data-text="ScanRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=26)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ScanRequest.txn_id">
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanRequest.bss_type_selector">
            <td><code>bss_type_selector</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#BssTypeSelector'>BssTypeSelector</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanRequest.bssid">
            <td><code>bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanRequest.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanRequest.scan_type">
            <td><code>scan_type</code></td>
            <td>
                <code><a class='link' href='#ScanTypes'>ScanTypes</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanRequest.probe_delay">
            <td><code>probe_delay</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanRequest.channel_list">
            <td><code>channel_list</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanRequest.min_channel_time">
            <td><code>min_channel_time</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanRequest.max_channel_time">
            <td><code>max_channel_time</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanRequest.ssid_list">
            <td><code>ssid_list</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;[32]?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ScanResult  {#ScanResult data-text="ScanResult"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=74)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ScanResult.txn_id">
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ScanResult.bss">
            <td><code>bss</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#BssDescription'>BssDescription</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetControlledPortRequest  {#SetControlledPortRequest data-text="SetControlledPortRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=78)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetControlledPortRequest.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetControlledPortRequest.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#ControlledPortState'>ControlledPortState</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetKeyDescriptor  {#SetKeyDescriptor data-text="SetKeyDescriptor"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=412)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetKeyDescriptor.key">
            <td><code>key</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetKeyDescriptor.key_id">
            <td><code>key_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetKeyDescriptor.key_type">
            <td><code>key_type</code></td>
            <td>
                <code><a class='link' href='#KeyType'>KeyType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetKeyDescriptor.address">
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetKeyDescriptor.rsc">
            <td><code>rsc</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetKeyDescriptor.cipher_suite_oui">
            <td><code>cipher_suite_oui</code></td>
            <td>
                <code>uint8[3]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetKeyDescriptor.cipher_suite_type">
            <td><code>cipher_suite_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetKeysRequest  {#SetKeysRequest data-text="SetKeysRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=423)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetKeysRequest.keylist">
            <td><code>keylist</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SetKeyDescriptor'>SetKeyDescriptor</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SignalReportIndication  {#SignalReportIndication data-text="SignalReportIndication"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=18)*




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

### StartCaptureFramesRequest  {#StartCaptureFramesRequest data-text="StartCaptureFramesRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=112)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StartCaptureFramesRequest.mgmt_frame_flags">
            <td><code>mgmt_frame_flags</code></td>
            <td>
                <code><a class='link' href='#MgmtFrameCaptureFlags'>MgmtFrameCaptureFlags</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StartCaptureFramesResponse  {#StartCaptureFramesResponse data-text="StartCaptureFramesResponse"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=116)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StartCaptureFramesResponse.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartCaptureFramesResponse.supported_mgmt_frames">
            <td><code>supported_mgmt_frames</code></td>
            <td>
                <code><a class='link' href='#MgmtFrameCaptureFlags'>MgmtFrameCaptureFlags</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StartConfirm  {#StartConfirm data-text="StartConfirm"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=383)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StartConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#StartResultCode'>StartResultCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StartRequest  {#StartRequest data-text="StartRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=328)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StartRequest.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartRequest.bss_type">
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#BssType'>BssType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartRequest.beacon_period">
            <td><code>beacon_period</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartRequest.dtim_period">
            <td><code>dtim_period</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartRequest.channel">
            <td><code>channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartRequest.capability_info">
            <td><code>capability_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartRequest.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartRequest.country">
            <td><code>country</code></td>
            <td>
                <code><a class='link' href='#Country'>Country</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartRequest.mesh_id">
            <td><code>mesh_id</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartRequest.rsne">
            <td><code>rsne</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartRequest.phy">
            <td><code>phy</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#PHY'>PHY</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartRequest.channel_bandwidth">
            <td><code>channel_bandwidth</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#ChannelBandwidth'>ChannelBandwidth</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StatsQueryResponse  {#StatsQueryResponse data-text="StatsQueryResponse"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=60)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StatsQueryResponse.stats">
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.stats/'>fuchsia.wlan.stats</a>/<a class='link' href='../fuchsia.wlan.stats/#IfaceStats'>IfaceStats</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StopConfirm  {#StopConfirm data-text="StopConfirm"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=399)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StopConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#StopResultCode'>StopResultCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StopRequest  {#StopRequest data-text="StopRequest"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=389)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StopRequest.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WmmParameter  {#WmmParameter data-text="WmmParameter"}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=61)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WmmParameter.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[18]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AssociateResultCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AssociateResultCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=218)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AssociateResultCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="AssociateResultCode.REFUSED_REASON_UNSPECIFIED">
            <td><code>REFUSED_REASON_UNSPECIFIED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="AssociateResultCode.REFUSED_NOT_AUTHENTICATED">
            <td><code>REFUSED_NOT_AUTHENTICATED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="AssociateResultCode.REFUSED_CAPABILITIES_MISMATCH">
            <td><code>REFUSED_CAPABILITIES_MISMATCH</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="AssociateResultCode.REFUSED_EXTERNAL_REASON">
            <td><code>REFUSED_EXTERNAL_REASON</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="AssociateResultCode.REFUSED_AP_OUT_OF_MEMORY">
            <td><code>REFUSED_AP_OUT_OF_MEMORY</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="AssociateResultCode.REFUSED_BASIC_RATES_MISMATCH">
            <td><code>REFUSED_BASIC_RATES_MISMATCH</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="AssociateResultCode.REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED">
            <td><code>REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="AssociateResultCode.REFUSED_TEMPORARILY">
            <td><code>REFUSED_TEMPORARILY</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr></table>

### AuthenticateResultCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AuthenticateResultCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=139)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AuthenticateResultCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="AuthenticateResultCode.REFUSED">
            <td><code>REFUSED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="AuthenticateResultCode.ANTI_CLOGGING_TOKEN_REQUIRED">
            <td><code>ANTI_CLOGGING_TOKEN_REQUIRED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="AuthenticateResultCode.FINITE_CYCLIC_GROUP_NOT_SUPPORTED">
            <td><code>FINITE_CYCLIC_GROUP_NOT_SUPPORTED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="AuthenticateResultCode.AUTHENTICATION_REJECTED">
            <td><code>AUTHENTICATION_REJECTED</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="AuthenticateResultCode.AUTH_FAILURE_TIMEOUT">
            <td><code>AUTH_FAILURE_TIMEOUT</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>

### AuthenticationTypes [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AuthenticationTypes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=118)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AuthenticationTypes.OPEN_SYSTEM">
            <td><code>OPEN_SYSTEM</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="AuthenticationTypes.SHARED_KEY">
            <td><code>SHARED_KEY</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="AuthenticationTypes.FAST_BSS_TRANSITION">
            <td><code>FAST_BSS_TRANSITION</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="AuthenticationTypes.SAE">
            <td><code>SAE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### ControlledPortState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ControlledPortState}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=83)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ControlledPortState.CLOSED">
            <td><code>CLOSED</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ControlledPortState.OPEN">
            <td><code>OPEN</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### EapolResultCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EapolResultCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=449)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EapolResultCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="EapolResultCode.TRANSMISSION_FAILURE">
            <td><code>TRANSMISSION_FAILURE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### JoinResultCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#JoinResultCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=106)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="JoinResultCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="JoinResultCode.JOIN_FAILURE_TIMEOUT">
            <td><code>JOIN_FAILURE_TIMEOUT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### KeyType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#KeyType}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=405)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="KeyType.GROUP">
            <td><code>GROUP</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="KeyType.PAIRWISE">
            <td><code>PAIRWISE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="KeyType.PEER_KEY">
            <td><code>PEER_KEY</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="KeyType.IGTK">
            <td><code>IGTK</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### MacRole [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#MacRole}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=31)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MacRole.CLIENT">
            <td><code>CLIENT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="MacRole.AP">
            <td><code>AP</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="MacRole.MESH">
            <td><code>MESH</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### ScanResultCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ScanResultCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=65)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ScanResultCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ScanResultCode.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ScanResultCode.INVALID_ARGS">
            <td><code>INVALID_ARGS</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ScanResultCode.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ScanResultCode.SHOULD_WAIT">
            <td><code>SHOULD_WAIT</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ScanResultCode.CANCELED_BY_DRIVER_OR_FIRMWARE">
            <td><code>CANCELED_BY_DRIVER_OR_FIRMWARE</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>

### ScanTypes [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ScanTypes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=18)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ScanTypes.ACTIVE">
            <td><code>ACTIVE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ScanTypes.PASSIVE">
            <td><code>PASSIVE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### StartResultCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StartResultCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=375)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StartResultCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="StartResultCode.BSS_ALREADY_STARTED_OR_JOINED">
            <td><code>BSS_ALREADY_STARTED_OR_JOINED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="StartResultCode.RESET_REQUIRED_BEFORE_START">
            <td><code>RESET_REQUIRED_BEFORE_START</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="StartResultCode.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="StartResultCode.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### StopResultCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StopResultCode}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=393)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StopResultCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="StopResultCode.BSS_ALREADY_STOPPED">
            <td><code>BSS_ALREADY_STOPPED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="StopResultCode.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>







## **BITS**

### MgmtFrameCaptureFlags [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#MgmtFrameCaptureFlags}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl;l=95)*

<p>Bits used to request management frame subtypes to be captured. Also used in
StartCaptureFramesResponse to indicate what management frames are supported.</p>
<p>These values are set at <code>1 &lt;&lt; MgmtFrameSubtypeValue</code>
See IEEE Std 802.11-2016, 9.2.4.1.3, for value of each management frame subtype</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MgmtFrameCaptureFlags.ASSOC_REQ">
            <td>ASSOC_REQ</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.ASSOC_RESP">
            <td>ASSOC_RESP</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.REASSOC_REQ">
            <td>REASSOC_REQ</td>
            <td>4</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.REASSOC_RESP">
            <td>REASSOC_RESP</td>
            <td>8</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.PROBE_REQ">
            <td>PROBE_REQ</td>
            <td>16</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.PROBE_RESP">
            <td>PROBE_RESP</td>
            <td>32</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.TIMING_AD">
            <td>TIMING_AD</td>
            <td>64</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.BEACON">
            <td>BEACON</td>
            <td>256</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.ATIM">
            <td>ATIM</td>
            <td>512</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.DISASSOC">
            <td>DISASSOC</td>
            <td>1024</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.AUTH">
            <td>AUTH</td>
            <td>2048</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.DEAUTH">
            <td>DEAUTH</td>
            <td>4096</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.ACTION">
            <td>ACTION</td>
            <td>8192</td>
            <td>
</td>
        </tr><tr id="MgmtFrameCaptureFlags.ACTION_NO_ACK">
            <td>ACTION_NO_ACK</td>
            <td>16384</td>
            <td>
</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_SSIDS_PER_SCAN_REQUEST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=24">MAX_SSIDS_PER_SCAN_REQUEST</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="WMM_PARAM_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=54">WMM_PARAM_LEN</a></td>
            <td>
                    <code>18</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>WFA WMM v1.2, 2.2.2 Table 5
Length of the WMM Parameter Element body. This does not include IE and vendor IE headers,
and only includes the QoS Info, reserved, and AC parameters fields.</p>

</td>
        </tr>
    <tr id="countryEnvironAll">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=314">countryEnvironAll</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="countryEnvironIndoor">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=316">countryEnvironIndoor</a></td>
            <td>
                    <code>73</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="countryEnvironNonCountry">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=317">countryEnvironNonCountry</a></td>
            <td>
                    <code>88</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="countryEnvironOutdoor">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=315">countryEnvironOutdoor</a></td>
            <td>
                    <code>79</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="QosInfo">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl;l=59">QosInfo</a></td>
            <td>
                <code>uint8</code></td>
            <td><p>WFA WMM v1.2, 2.2.1</p>

</td>
        </tr></table>

