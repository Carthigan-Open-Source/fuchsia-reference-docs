[TOC]

# fuchsia.wlan.mlme


## **PROTOCOLS**

## Connector {#Connector}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#793)*

<p>This protocol is used to connect to the interface's underlying MLME.</p>

### Connect {#fuchsia.wlan.mlme/Connector.Connect}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#MLME'>MLME</a>&gt;</code>
            </td>
        </tr></table>



## MLME {#MLME}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#673)*


### AssociateConf {#fuchsia.wlan.mlme/MLME.AssociateConf}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#AssociateConfirm'>AssociateConfirm</a></code>
            </td>
        </tr></table>

### AssociateInd {#fuchsia.wlan.mlme/MLME.AssociateInd}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#AssociateIndication'>AssociateIndication</a></code>
            </td>
        </tr></table>

### AssociateReq {#fuchsia.wlan.mlme/MLME.AssociateReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#AssociateRequest'>AssociateRequest</a></code>
            </td>
        </tr></table>



### AssociateResp {#fuchsia.wlan.mlme/MLME.AssociateResp}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#AssociateResponse'>AssociateResponse</a></code>
            </td>
        </tr></table>



### AuthenticateConf {#fuchsia.wlan.mlme/MLME.AuthenticateConf}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#AuthenticateConfirm'>AuthenticateConfirm</a></code>
            </td>
        </tr></table>

### AuthenticateInd {#fuchsia.wlan.mlme/MLME.AuthenticateInd}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#AuthenticateIndication'>AuthenticateIndication</a></code>
            </td>
        </tr></table>

### AuthenticateReq {#fuchsia.wlan.mlme/MLME.AuthenticateReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#AuthenticateRequest'>AuthenticateRequest</a></code>
            </td>
        </tr></table>



### AuthenticateResp {#fuchsia.wlan.mlme/MLME.AuthenticateResp}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#AuthenticateResponse'>AuthenticateResponse</a></code>
            </td>
        </tr></table>



### DeauthenticateConf {#fuchsia.wlan.mlme/MLME.DeauthenticateConf}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#DeauthenticateConfirm'>DeauthenticateConfirm</a></code>
            </td>
        </tr></table>

### DeauthenticateInd {#fuchsia.wlan.mlme/MLME.DeauthenticateInd}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#DeauthenticateIndication'>DeauthenticateIndication</a></code>
            </td>
        </tr></table>

### DeauthenticateReq {#fuchsia.wlan.mlme/MLME.DeauthenticateReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#DeauthenticateRequest'>DeauthenticateRequest</a></code>
            </td>
        </tr></table>



### DeleteKeysReq {#fuchsia.wlan.mlme/MLME.DeleteKeysReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#DeleteKeysRequest'>DeleteKeysRequest</a></code>
            </td>
        </tr></table>



### DisassociateConf {#fuchsia.wlan.mlme/MLME.DisassociateConf}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#DisassociateConfirm'>DisassociateConfirm</a></code>
            </td>
        </tr></table>

### DisassociateInd {#fuchsia.wlan.mlme/MLME.DisassociateInd}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#DisassociateIndication'>DisassociateIndication</a></code>
            </td>
        </tr></table>

### DisassociateReq {#fuchsia.wlan.mlme/MLME.DisassociateReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#DisassociateRequest'>DisassociateRequest</a></code>
            </td>
        </tr></table>



### EapolConf {#fuchsia.wlan.mlme/MLME.EapolConf}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#EapolConfirm'>EapolConfirm</a></code>
            </td>
        </tr></table>

### EapolInd {#fuchsia.wlan.mlme/MLME.EapolInd}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#EapolIndication'>EapolIndication</a></code>
            </td>
        </tr></table>

### EapolReq {#fuchsia.wlan.mlme/MLME.EapolReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#EapolRequest'>EapolRequest</a></code>
            </td>
        </tr></table>



### FinalizeAssociationReq {#fuchsia.wlan.mlme/MLME.FinalizeAssociationReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cap</code></td>
            <td>
                <code><a class='link' href='#NegotiatedCapabilities'>NegotiatedCapabilities</a></code>
            </td>
        </tr></table>



### GetMeshPathTableReq {#fuchsia.wlan.mlme/MLME.GetMeshPathTableReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#GetMeshPathTableRequest'>GetMeshPathTableRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.mesh/'>fuchsia.wlan.mesh</a>/<a class='link' href='../fuchsia.wlan.mesh/#MeshPathTable'>MeshPathTable</a></code>
            </td>
        </tr></table>

### GetMinstrelStats {#fuchsia.wlan.mlme/MLME.GetMinstrelStats}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#MinstrelStatsRequest'>MinstrelStatsRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#MinstrelStatsResponse'>MinstrelStatsResponse</a></code>
            </td>
        </tr></table>

### IncomingMpConfirmAction {#fuchsia.wlan.mlme/MLME.IncomingMpConfirmAction}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringConfirmAction'>MeshPeeringConfirmAction</a></code>
            </td>
        </tr></table>

### IncomingMpOpenAction {#fuchsia.wlan.mlme/MLME.IncomingMpOpenAction}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringOpenAction'>MeshPeeringOpenAction</a></code>
            </td>
        </tr></table>

### JoinConf {#fuchsia.wlan.mlme/MLME.JoinConf}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#JoinConfirm'>JoinConfirm</a></code>
            </td>
        </tr></table>

### JoinReq {#fuchsia.wlan.mlme/MLME.JoinReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#JoinRequest'>JoinRequest</a></code>
            </td>
        </tr></table>



### ListMinstrelPeers {#fuchsia.wlan.mlme/MLME.ListMinstrelPeers}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#MinstrelListResponse'>MinstrelListResponse</a></code>
            </td>
        </tr></table>

### MeshPeeringEstablished {#fuchsia.wlan.mlme/MLME.MeshPeeringEstablished}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peering</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringParams'>MeshPeeringParams</a></code>
            </td>
        </tr></table>



### OnChannelSwitched {#fuchsia.wlan.mlme/MLME.OnChannelSwitched}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ChannelSwitchInfo'>ChannelSwitchInfo</a></code>
            </td>
        </tr></table>

### OnPmkAvailable {#fuchsia.wlan.mlme/MLME.OnPmkAvailable}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#PmkInfo'>PmkInfo</a></code>
            </td>
        </tr></table>

### OnSaeFrameRx {#fuchsia.wlan.mlme/MLME.OnSaeFrameRx}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#SaeFrame'>SaeFrame</a></code>
            </td>
        </tr></table>

### OnSaeHandshakeInd {#fuchsia.wlan.mlme/MLME.OnSaeHandshakeInd}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#SaeHandshakeIndication'>SaeHandshakeIndication</a></code>
            </td>
        </tr></table>

### OnScanEnd {#fuchsia.wlan.mlme/MLME.OnScanEnd}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>end</code></td>
            <td>
                <code><a class='link' href='#ScanEnd'>ScanEnd</a></code>
            </td>
        </tr></table>

### OnScanResult {#fuchsia.wlan.mlme/MLME.OnScanResult}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ScanResult'>ScanResult</a></code>
            </td>
        </tr></table>

### QueryDeviceInfo {#fuchsia.wlan.mlme/MLME.QueryDeviceInfo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#DeviceInfo'>DeviceInfo</a></code>
            </td>
        </tr></table>

### RelayCapturedFrame {#fuchsia.wlan.mlme/MLME.RelayCapturedFrame}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#CapturedFrameResult'>CapturedFrameResult</a></code>
            </td>
        </tr></table>

### ResetReq {#fuchsia.wlan.mlme/MLME.ResetReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#ResetRequest'>ResetRequest</a></code>
            </td>
        </tr></table>



### SaeFrameTx {#fuchsia.wlan.mlme/MLME.SaeFrameTx}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#SaeFrame'>SaeFrame</a></code>
            </td>
        </tr></table>



### SaeHandshakeResp {#fuchsia.wlan.mlme/MLME.SaeHandshakeResp}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#SaeHandshakeResponse'>SaeHandshakeResponse</a></code>
            </td>
        </tr></table>



### SendMpConfirmAction {#fuchsia.wlan.mlme/MLME.SendMpConfirmAction}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringConfirmAction'>MeshPeeringConfirmAction</a></code>
            </td>
        </tr></table>



### SendMpOpenAction {#fuchsia.wlan.mlme/MLME.SendMpOpenAction}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringOpenAction'>MeshPeeringOpenAction</a></code>
            </td>
        </tr></table>



### SetControlledPort {#fuchsia.wlan.mlme/MLME.SetControlledPort}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#SetControlledPortRequest'>SetControlledPortRequest</a></code>
            </td>
        </tr></table>



### SetKeysReq {#fuchsia.wlan.mlme/MLME.SetKeysReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#SetKeysRequest'>SetKeysRequest</a></code>
            </td>
        </tr></table>



### SignalReport {#fuchsia.wlan.mlme/MLME.SignalReport}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#SignalReportIndication'>SignalReportIndication</a></code>
            </td>
        </tr></table>

### StartCaptureFrames {#fuchsia.wlan.mlme/MLME.StartCaptureFrames}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#StartCaptureFramesRequest'>StartCaptureFramesRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#StartCaptureFramesResponse'>StartCaptureFramesResponse</a></code>
            </td>
        </tr></table>

### StartConf {#fuchsia.wlan.mlme/MLME.StartConf}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#StartConfirm'>StartConfirm</a></code>
            </td>
        </tr></table>

### StartReq {#fuchsia.wlan.mlme/MLME.StartReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#StartRequest'>StartRequest</a></code>
            </td>
        </tr></table>



### StartScan {#fuchsia.wlan.mlme/MLME.StartScan}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#ScanRequest'>ScanRequest</a></code>
            </td>
        </tr></table>



### StatsQueryReq {#fuchsia.wlan.mlme/MLME.StatsQueryReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### StatsQueryResp {#fuchsia.wlan.mlme/MLME.StatsQueryResp}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#StatsQueryResponse'>StatsQueryResponse</a></code>
            </td>
        </tr></table>

### StopCaptureFrames {#fuchsia.wlan.mlme/MLME.StopCaptureFrames}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### StopConf {#fuchsia.wlan.mlme/MLME.StopConf}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#StopConfirm'>StopConfirm</a></code>
            </td>
        </tr></table>

### StopReq {#fuchsia.wlan.mlme/MLME.StopReq}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#StopRequest'>StopRequest</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### AssociateConfirm {#AssociateConfirm}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#392)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AssociateConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#AssociateResultCodes'>AssociateResultCodes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateConfirm.association_id">
            <td><code>association_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateConfirm.cap_info">
            <td><code>cap_info</code></td>
            <td>
                <code><a class='link' href='#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateConfirm.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateConfirm.wmm_param">
            <td><code>wmm_param</code></td>
            <td>
                <code><a class='link' href='#WmmParameter'>WmmParameter</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateConfirm.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateConfirm.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### AssociateIndication {#AssociateIndication}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#410)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AssociateIndication.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateIndication.cap">
            <td><code>cap</code></td>
            <td>
                <code><a class='link' href='#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateIndication.listen_interval">
            <td><code>listen_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateIndication.ssid">
            <td><code>ssid</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateIndication.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateIndication.rsne">
            <td><code>rsne</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### AssociateRequest {#AssociateRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#363)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AssociateRequest.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.cap_info">
            <td><code>cap_info</code></td>
            <td>
                <code><a class='link' href='#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.qos_capable">
            <td><code>qos_capable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.qos_info">
            <td><code>qos_info</code></td>
            <td>
                <code><a class='link' href='#QosInfo'>QosInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.rsne">
            <td><code>rsne</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateRequest.vendor_ies">
            <td><code>vendor_ies</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### AssociateResponse {#AssociateResponse}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#424)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AssociateResponse.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateResponse.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#AssociateResultCodes'>AssociateResultCodes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateResponse.association_id">
            <td><code>association_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateResponse.cap">
            <td><code>cap</code></td>
            <td>
                <code><a class='link' href='#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AssociateResponse.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### AuthenticateConfirm {#AuthenticateConfirm}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#239)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthenticateConfirm.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AuthenticateConfirm.auth_type">
            <td><code>auth_type</code></td>
            <td>
                <code><a class='link' href='#AuthenticationTypes'>AuthenticationTypes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AuthenticateConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#AuthenticateResultCodes'>AuthenticateResultCodes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### AuthenticateIndication {#AuthenticateIndication}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#249)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthenticateIndication.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AuthenticateIndication.auth_type">
            <td><code>auth_type</code></td>
            <td>
                <code><a class='link' href='#AuthenticationTypes'>AuthenticationTypes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### AuthenticateRequest {#AuthenticateRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#216)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthenticateRequest.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AuthenticateRequest.auth_type">
            <td><code>auth_type</code></td>
            <td>
                <code><a class='link' href='#AuthenticationTypes'>AuthenticationTypes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AuthenticateRequest.auth_failure_timeout">
            <td><code>auth_failure_timeout</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AuthenticateRequest.sae_password">
            <td><code>sae_password</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### AuthenticateResponse {#AuthenticateResponse}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#258)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthenticateResponse.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AuthenticateResponse.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#AuthenticateResultCodes'>AuthenticateResultCodes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BSSDescription {#BSSDescription}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#110)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BSSDescription.bssid">
            <td><code>bssid</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.ssid">
            <td><code>ssid</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.bss_type">
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='#BSSTypes'>BSSTypes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.beacon_period">
            <td><code>beacon_period</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.dtim_period">
            <td><code>dtim_period</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.timestamp">
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.local_time">
            <td><code>local_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.cap">
            <td><code>cap</code></td>
            <td>
                <code><a class='link' href='#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.country">
            <td><code>country</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.rsne">
            <td><code>rsne</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.vendor_ies">
            <td><code>vendor_ies</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td><p>All vendor info elements present in the beacon frame. E.g. this may include a WPA1 IE.
This slice should be a valid chain of IEs including IE headers for each element.</p>
</td>
            <td>No default</td>
        </tr><tr id="BSSDescription.rcpi_dbmh">
            <td><code>rcpi_dbmh</code></td>
            <td>
                <code>int16</code>
            </td>
            <td><p>As per IEEE 802.11-2016, RCPI indicates total channel power (rssi, snr and noise) of
the received frame measured on the channel at the antenna connector. This value is
specifically meant for beacon reception.</p>
</td>
            <td>No default</td>
        </tr><tr id="BSSDescription.rsni_dbh">
            <td><code>rsni_dbh</code></td>
            <td>
                <code>int16</code>
            </td>
            <td><p>As per IEEE 802.11-2016, RSNI indicates SNR + interference ratio of received frame.
This value is specifically meant for beacon reception.</p>
</td>
            <td>No default</td>
        </tr><tr id="BSSDescription.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.ht_op">
            <td><code>ht_op</code></td>
            <td>
                <code><a class='link' href='#HtOperation'>HtOperation</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.vht_op">
            <td><code>vht_op</code></td>
            <td>
                <code><a class='link' href='#VhtOperation'>VhtOperation</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.chan">
            <td><code>chan</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanChan'>WlanChan</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BSSDescription.snr_db">
            <td><code>snr_db</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BandCapabilities {#BandCapabilities}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#38)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BandCapabilities.band_id">
            <td><code>band_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#Band'>Band</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BandCapabilities.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BandCapabilities.base_frequency">
            <td><code>base_frequency</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BandCapabilities.channels">
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BandCapabilities.cap">
            <td><code>cap</code></td>
            <td>
                <code><a class='link' href='#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BandCapabilities.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BandCapabilities.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CapturedFrameResult {#CapturedFrameResult}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#120)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CapturedFrameResult.frame">
            <td><code>frame</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ChannelSwitchInfo {#ChannelSwitchInfo}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#127)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ChannelSwitchInfo.new_channel">
            <td><code>new_channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Country {#Country}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#484)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Country.alpha2">
            <td><code>alpha2</code></td>
            <td>
                <code>uint8[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Country.suffix">
            <td><code>suffix</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeauthenticateConfirm {#DeauthenticateConfirm}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#345)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeauthenticateConfirm.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeauthenticateIndication {#DeauthenticateIndication}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#351)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeauthenticateIndication.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeauthenticateIndication.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='#ReasonCode'>ReasonCode</a></code>
            </td>
            <td></td>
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

### DeauthenticateRequest {#DeauthenticateRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#336)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeauthenticateRequest.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeauthenticateRequest.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='#ReasonCode'>ReasonCode</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeleteKeyDescriptor {#DeleteKeyDescriptor}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#593)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeleteKeyDescriptor.key_id">
            <td><code>key_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeleteKeyDescriptor.key_type">
            <td><code>key_type</code></td>
            <td>
                <code><a class='link' href='#KeyType'>KeyType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeleteKeyDescriptor.address">
            <td><code>address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeleteKeysRequest {#DeleteKeysRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#599)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeleteKeysRequest.keylist">
            <td><code>keylist</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeleteKeyDescriptor'>DeleteKeyDescriptor</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeviceInfo {#DeviceInfo}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceInfo.mac_addr">
            <td><code>mac_addr</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeviceInfo.role">
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='#MacRole'>MacRole</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeviceInfo.bands">
            <td><code>bands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BandCapabilities'>BandCapabilities</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeviceInfo.driver_features">
            <td><code>driver_features</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#DriverFeature'>DriverFeature</a>&gt;[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DeviceInfo.qos_capable">
            <td><code>qos_capable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DisassociateConfirm {#DisassociateConfirm}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#452)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisassociateConfirm.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DisassociateIndication {#DisassociateIndication}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#458)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisassociateIndication.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisassociateIndication.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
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

### DisassociateRequest {#DisassociateRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#443)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DisassociateRequest.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DisassociateRequest.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### EapolConfirm {#EapolConfirm}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#619)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EapolConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#EapolResultCodes'>EapolResultCodes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### EapolIndication {#EapolIndication}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#24)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EapolIndication.src_addr">
            <td><code>src_addr</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="EapolIndication.dst_addr">
            <td><code>dst_addr</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="EapolIndication.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### EapolRequest {#EapolRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#605)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EapolRequest.src_addr">
            <td><code>src_addr</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="EapolRequest.dst_addr">
            <td><code>dst_addr</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="EapolRequest.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### GetMeshPathTableRequest {#GetMeshPathTableRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#667)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GetMeshPathTableRequest.dummy">
            <td><code>dummy</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HtCapabilities {#HtCapabilities}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#86)*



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
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#91)*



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

### JoinConfirm {#JoinConfirm}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#202)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="JoinConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#JoinResultCodes'>JoinResultCodes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### JoinRequest {#JoinRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#176)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="JoinRequest.selected_bss">
            <td><code>selected_bss</code></td>
            <td>
                <code><a class='link' href='#BSSDescription'>BSSDescription</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="JoinRequest.join_failure_timeout">
            <td><code>join_failure_timeout</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="JoinRequest.nav_sync_delay">
            <td><code>nav_sync_delay</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="JoinRequest.op_rates">
            <td><code>op_rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="JoinRequest.phy">
            <td><code>phy</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#PHY'>PHY</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="JoinRequest.cbw">
            <td><code>cbw</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#CBW'>CBW</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MeshConfiguration {#MeshConfiguration}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#624)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshConfiguration.active_path_sel_proto_id">
            <td><code>active_path_sel_proto_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshConfiguration.active_path_sel_metric_id">
            <td><code>active_path_sel_metric_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshConfiguration.congest_ctrl_method_id">
            <td><code>congest_ctrl_method_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshConfiguration.sync_method_id">
            <td><code>sync_method_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshConfiguration.auth_proto_id">
            <td><code>auth_proto_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshConfiguration.mesh_formation_info">
            <td><code>mesh_formation_info</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshConfiguration.mesh_capability">
            <td><code>mesh_capability</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MeshPeeringCommon {#MeshPeeringCommon}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#635)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshPeeringCommon.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.protocol_id">
            <td><code>protocol_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.local_link_id">
            <td><code>local_link_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.mesh_id">
            <td><code>mesh_id</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.mesh_config">
            <td><code>mesh_config</code></td>
            <td>
                <code><a class='link' href='#MeshConfiguration'>MeshConfiguration</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.ht_op">
            <td><code>ht_op</code></td>
            <td>
                <code><a class='link' href='#HtOperation'>HtOperation</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringCommon.vht_op">
            <td><code>vht_op</code></td>
            <td>
                <code><a class='link' href='#VhtOperation'>VhtOperation</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MeshPeeringConfirmAction {#MeshPeeringConfirmAction}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#654)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshPeeringConfirmAction.common">
            <td><code>common</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringCommon'>MeshPeeringCommon</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringConfirmAction.aid">
            <td><code>aid</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringConfirmAction.peer_link_id">
            <td><code>peer_link_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MeshPeeringOpenAction {#MeshPeeringOpenAction}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#649)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshPeeringOpenAction.common">
            <td><code>common</code></td>
            <td>
                <code><a class='link' href='#MeshPeeringCommon'>MeshPeeringCommon</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MeshPeeringParams {#MeshPeeringParams}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#660)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshPeeringParams.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringParams.local_aid">
            <td><code>local_aid</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MeshPeeringParams.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MinstrelListResponse {#MinstrelListResponse}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#63)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MinstrelListResponse.peers">
            <td><code>peers</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.minstrel/'>fuchsia.wlan.minstrel</a>/<a class='link' href='../fuchsia.wlan.minstrel/#Peers'>Peers</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MinstrelStatsRequest {#MinstrelStatsRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#67)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MinstrelStatsRequest.mac_addr">
            <td><code>mac_addr</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MinstrelStatsResponse {#MinstrelStatsResponse}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#71)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MinstrelStatsResponse.peer">
            <td><code>peer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.minstrel/'>fuchsia.wlan.minstrel</a>/<a class='link' href='../fuchsia.wlan.minstrel/#Peer'>Peer</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NegotiatedCapabilities {#NegotiatedCapabilities}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#135)*

<p>Non-IEEE custom structure to inform a SoftMAC device about the association negotiation outcome.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NegotiatedCapabilities.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanChan'>WlanChan</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NegotiatedCapabilities.cap_info">
            <td><code>cap_info</code></td>
            <td>
                <code><a class='link' href='#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NegotiatedCapabilities.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NegotiatedCapabilities.wmm_param">
            <td><code>wmm_param</code></td>
            <td>
                <code><a class='link' href='#WmmParameter'>WmmParameter</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NegotiatedCapabilities.ht_cap">
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='#HtCapabilities'>HtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NegotiatedCapabilities.vht_cap">
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='#VhtCapabilities'>VhtCapabilities</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PmkInfo {#PmkInfo}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#144)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PmkInfo.pmk">
            <td><code>pmk</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PmkInfo.pmkid">
            <td><code>pmkid</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ResetRequest {#ResetRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#470)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ResetRequest.sta_address">
            <td><code>sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ResetRequest.set_default_mib">
            <td><code>set_default_mib</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SaeFrame {#SaeFrame}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#158)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SaeFrame.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SaeFrame.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#AuthenticateResultCodes'>AuthenticateResultCodes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SaeFrame.seq_num">
            <td><code>seq_num</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SaeFrame.sae_fields">
            <td><code>sae_fields</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SaeHandshakeIndication {#SaeHandshakeIndication}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#149)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SaeHandshakeIndication.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SaeHandshakeResponse {#SaeHandshakeResponse}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#153)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SaeHandshakeResponse.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SaeHandshakeResponse.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#AuthenticateResultCodes'>AuthenticateResultCodes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ScanEnd {#ScanEnd}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#169)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ScanEnd.txn_id">
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ScanEnd.code">
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#ScanResultCodes'>ScanResultCodes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ScanRequest {#ScanRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ScanRequest.txn_id">
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ScanRequest.bss_type">
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='#BSSTypes'>BSSTypes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ScanRequest.bssid">
            <td><code>bssid</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ScanRequest.ssid">
            <td><code>ssid</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ScanRequest.scan_type">
            <td><code>scan_type</code></td>
            <td>
                <code><a class='link' href='#ScanTypes'>ScanTypes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ScanRequest.probe_delay">
            <td><code>probe_delay</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ScanRequest.channel_list">
            <td><code>channel_list</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ScanRequest.min_channel_time">
            <td><code>min_channel_time</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ScanRequest.max_channel_time">
            <td><code>max_channel_time</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ScanRequest.ssid_list">
            <td><code>ssid_list</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ScanResult {#ScanResult}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#164)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ScanResult.txn_id">
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ScanResult.bss">
            <td><code>bss</code></td>
            <td>
                <code><a class='link' href='#BSSDescription'>BSSDescription</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SetControlledPortRequest {#SetControlledPortRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#77)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetControlledPortRequest.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetControlledPortRequest.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#ControlledPortState'>ControlledPortState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SetKeyDescriptor {#SetKeyDescriptor}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#576)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetKeyDescriptor.key">
            <td><code>key</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetKeyDescriptor.key_id">
            <td><code>key_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetKeyDescriptor.key_type">
            <td><code>key_type</code></td>
            <td>
                <code><a class='link' href='#KeyType'>KeyType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetKeyDescriptor.address">
            <td><code>address</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetKeyDescriptor.rsc">
            <td><code>rsc</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetKeyDescriptor.cipher_suite_oui">
            <td><code>cipher_suite_oui</code></td>
            <td>
                <code>uint8[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetKeyDescriptor.cipher_suite_type">
            <td><code>cipher_suite_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SetKeysRequest {#SetKeysRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#587)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetKeysRequest.keylist">
            <td><code>keylist</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SetKeyDescriptor'>SetKeyDescriptor</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SignalReportIndication {#SignalReportIndication}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SignalReportIndication.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SignalReportIndication.snr_db">
            <td><code>snr_db</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StartCaptureFramesRequest {#StartCaptureFramesRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#111)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StartCaptureFramesRequest.mgmt_frame_flags">
            <td><code>mgmt_frame_flags</code></td>
            <td>
                <code><a class='link' href='#MgmtFrameCaptureFlags'>MgmtFrameCaptureFlags</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StartCaptureFramesResponse {#StartCaptureFramesResponse}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#115)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StartCaptureFramesResponse.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartCaptureFramesResponse.supported_mgmt_frames">
            <td><code>supported_mgmt_frames</code></td>
            <td>
                <code><a class='link' href='#MgmtFrameCaptureFlags'>MgmtFrameCaptureFlags</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StartConfirm {#StartConfirm}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#547)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StartConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#StartResultCodes'>StartResultCodes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StartRequest {#StartRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#492)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StartRequest.ssid">
            <td><code>ssid</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartRequest.bss_type">
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='#BSSTypes'>BSSTypes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartRequest.beacon_period">
            <td><code>beacon_period</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartRequest.dtim_period">
            <td><code>dtim_period</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartRequest.channel">
            <td><code>channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartRequest.cap">
            <td><code>cap</code></td>
            <td>
                <code><a class='link' href='#CapabilityInfo'>CapabilityInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartRequest.rates">
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;[22]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartRequest.country">
            <td><code>country</code></td>
            <td>
                <code><a class='link' href='#Country'>Country</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartRequest.mesh_id">
            <td><code>mesh_id</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartRequest.rsne">
            <td><code>rsne</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartRequest.phy">
            <td><code>phy</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#PHY'>PHY</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartRequest.cbw">
            <td><code>cbw</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#CBW'>CBW</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StatsQueryResponse {#StatsQueryResponse}
*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#59)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StatsQueryResponse.stats">
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.stats/'>fuchsia.wlan.stats</a>/<a class='link' href='../fuchsia.wlan.stats/#IfaceStats'>IfaceStats</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StopConfirm {#StopConfirm}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#563)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StopConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#StopResultCodes'>StopResultCodes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StopRequest {#StopRequest}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#553)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StopRequest.ssid">
            <td><code>ssid</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VhtCapabilities {#VhtCapabilities}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#96)*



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
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#101)*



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

### WmmParameter {#WmmParameter}
*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#105)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WmmParameter.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[18]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AssociateResultCodes {#AssociateResultCodes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#380)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AssociateResultCodes.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="AssociateResultCodes.REFUSED_REASON_UNSPECIFIED">
            <td><code>REFUSED_REASON_UNSPECIFIED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="AssociateResultCodes.REFUSED_NOT_AUTHENTICATED">
            <td><code>REFUSED_NOT_AUTHENTICATED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="AssociateResultCodes.REFUSED_CAPABILITIES_MISMATCH">
            <td><code>REFUSED_CAPABILITIES_MISMATCH</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="AssociateResultCodes.REFUSED_EXTERNAL_REASON">
            <td><code>REFUSED_EXTERNAL_REASON</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="AssociateResultCodes.REFUSED_AP_OUT_OF_MEMORY">
            <td><code>REFUSED_AP_OUT_OF_MEMORY</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="AssociateResultCodes.REFUSED_BASIC_RATES_MISMATCH">
            <td><code>REFUSED_BASIC_RATES_MISMATCH</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr id="AssociateResultCodes.REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED">
            <td><code>REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED</code></td>
            <td><code>7</code></td>
            <td></td>
        </tr><tr id="AssociateResultCodes.REFUSED_TEMPORARILY">
            <td><code>REFUSED_TEMPORARILY</code></td>
            <td><code>8</code></td>
            <td></td>
        </tr></table>

### AuthenticateResultCodes {#AuthenticateResultCodes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#229)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AuthenticateResultCodes.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="AuthenticateResultCodes.REFUSED">
            <td><code>REFUSED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="AuthenticateResultCodes.ANTI_CLOGGING_TOKEN_REQUIRED">
            <td><code>ANTI_CLOGGING_TOKEN_REQUIRED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="AuthenticateResultCodes.FINITE_CYCLIC_GROUP_NOT_SUPPORTED">
            <td><code>FINITE_CYCLIC_GROUP_NOT_SUPPORTED</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="AuthenticateResultCodes.AUTHENTICATION_REJECTED">
            <td><code>AUTHENTICATION_REJECTED</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="AuthenticateResultCodes.AUTH_FAILURE_TIMEOUT">
            <td><code>AUTH_FAILURE_TIMEOUT</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr></table>

### AuthenticationTypes {#AuthenticationTypes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#208)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AuthenticationTypes.OPEN_SYSTEM">
            <td><code>OPEN_SYSTEM</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="AuthenticationTypes.SHARED_KEY">
            <td><code>SHARED_KEY</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="AuthenticationTypes.FAST_BSS_TRANSITION">
            <td><code>FAST_BSS_TRANSITION</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="AuthenticationTypes.SAE">
            <td><code>SAE</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>

### BSSTypes {#BSSTypes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#17)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BSSTypes.INFRASTRUCTURE">
            <td><code>INFRASTRUCTURE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="BSSTypes.PERSONAL">
            <td><code>PERSONAL</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="BSSTypes.INDEPENDENT">
            <td><code>INDEPENDENT</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="BSSTypes.MESH">
            <td><code>MESH</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="BSSTypes.ANY_BSS">
            <td><code>ANY_BSS</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr></table>

### ControlledPortState {#ControlledPortState}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#82)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ControlledPortState.CLOSED">
            <td><code>CLOSED</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="ControlledPortState.OPEN">
            <td><code>OPEN</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### EapolResultCodes {#EapolResultCodes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#613)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EapolResultCodes.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="EapolResultCodes.TRANSMISSION_FAILURE">
            <td><code>TRANSMISSION_FAILURE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### JoinResultCodes {#JoinResultCodes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#196)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="JoinResultCodes.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="JoinResultCodes.JOIN_FAILURE_TIMEOUT">
            <td><code>JOIN_FAILURE_TIMEOUT</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### KeyType {#KeyType}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#569)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="KeyType.GROUP">
            <td><code>GROUP</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="KeyType.PAIRWISE">
            <td><code>PAIRWISE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="KeyType.PEER_KEY">
            <td><code>PEER_KEY</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="KeyType.IGTK">
            <td><code>IGTK</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>

### MacRole {#MacRole}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#30)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MacRole.CLIENT">
            <td><code>CLIENT</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="MacRole.AP">
            <td><code>AP</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="MacRole.MESH">
            <td><code>MESH</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### ReasonCode {#ReasonCode}
Type: <code>uint16</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#268)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ReasonCode.UNSPECIFIED_REASON">
            <td><code>UNSPECIFIED_REASON</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="ReasonCode.INVALID_AUTHENTICATION">
            <td><code>INVALID_AUTHENTICATION</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="ReasonCode.LEAVING_NETWORK_DEAUTH">
            <td><code>LEAVING_NETWORK_DEAUTH</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="ReasonCode.REASON_INACTIVITY">
            <td><code>REASON_INACTIVITY</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="ReasonCode.NO_MORE_STAS">
            <td><code>NO_MORE_STAS</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="ReasonCode.INVALID_CLASS2_FRAME">
            <td><code>INVALID_CLASS2_FRAME</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr id="ReasonCode.INVALID_CLASS3_FRAME">
            <td><code>INVALID_CLASS3_FRAME</code></td>
            <td><code>7</code></td>
            <td></td>
        </tr><tr id="ReasonCode.LEAVING_NETWORK_DISASSOC">
            <td><code>LEAVING_NETWORK_DISASSOC</code></td>
            <td><code>8</code></td>
            <td></td>
        </tr><tr id="ReasonCode.NOT_AUTHENTICATED">
            <td><code>NOT_AUTHENTICATED</code></td>
            <td><code>9</code></td>
            <td></td>
        </tr><tr id="ReasonCode.UNACCEPTABLE_POWER_CA">
            <td><code>UNACCEPTABLE_POWER_CA</code></td>
            <td><code>10</code></td>
            <td></td>
        </tr><tr id="ReasonCode.UNACCEPTABLE_SUPPORTED_CHANNELS">
            <td><code>UNACCEPTABLE_SUPPORTED_CHANNELS</code></td>
            <td><code>11</code></td>
            <td></td>
        </tr><tr id="ReasonCode.BSS_TRANSITION_DISASSOC">
            <td><code>BSS_TRANSITION_DISASSOC</code></td>
            <td><code>12</code></td>
            <td></td>
        </tr><tr id="ReasonCode.REASON_INVALID_ELEMENT">
            <td><code>REASON_INVALID_ELEMENT</code></td>
            <td><code>13</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MIC_FAILURE">
            <td><code>MIC_FAILURE</code></td>
            <td><code>14</code></td>
            <td></td>
        </tr><tr id="ReasonCode.FOURWAY_HANDSHAKE_TIMEOUT">
            <td><code>FOURWAY_HANDSHAKE_TIMEOUT</code></td>
            <td><code>15</code></td>
            <td></td>
        </tr><tr id="ReasonCode.GK_HANDSHAKE_TIMEOUT">
            <td><code>GK_HANDSHAKE_TIMEOUT</code></td>
            <td><code>16</code></td>
            <td></td>
        </tr><tr id="ReasonCode.HANDSHAKE_ELEMENT_MISMATCH">
            <td><code>HANDSHAKE_ELEMENT_MISMATCH</code></td>
            <td><code>17</code></td>
            <td></td>
        </tr><tr id="ReasonCode.REASON_INVALID_GROUP_CIPHER">
            <td><code>REASON_INVALID_GROUP_CIPHER</code></td>
            <td><code>18</code></td>
            <td></td>
        </tr><tr id="ReasonCode.REASON_INVALID_PAIRWISE_CIPHER">
            <td><code>REASON_INVALID_PAIRWISE_CIPHER</code></td>
            <td><code>19</code></td>
            <td></td>
        </tr><tr id="ReasonCode.REASON_INVALID_AKMP">
            <td><code>REASON_INVALID_AKMP</code></td>
            <td><code>20</code></td>
            <td></td>
        </tr><tr id="ReasonCode.UNSUPPORTED_RSNE_VERSION">
            <td><code>UNSUPPORTED_RSNE_VERSION</code></td>
            <td><code>21</code></td>
            <td></td>
        </tr><tr id="ReasonCode.INVALID_RSNE_CAPABILITIES">
            <td><code>INVALID_RSNE_CAPABILITIES</code></td>
            <td><code>22</code></td>
            <td></td>
        </tr><tr id="ReasonCode.IEEE802_1_X_AUTH_FAILED">
            <td><code>IEEE802_1_X_AUTH_FAILED</code></td>
            <td><code>23</code></td>
            <td></td>
        </tr><tr id="ReasonCode.REASON_CIPHER_OUT_OF_POLICY">
            <td><code>REASON_CIPHER_OUT_OF_POLICY</code></td>
            <td><code>24</code></td>
            <td></td>
        </tr><tr id="ReasonCode.TDLS_PEER_UNREACHABLE">
            <td><code>TDLS_PEER_UNREACHABLE</code></td>
            <td><code>25</code></td>
            <td></td>
        </tr><tr id="ReasonCode.TDLS_UNSPECIFIED_REASON">
            <td><code>TDLS_UNSPECIFIED_REASON</code></td>
            <td><code>26</code></td>
            <td></td>
        </tr><tr id="ReasonCode.SSP_REQUESTED_DISASSOC">
            <td><code>SSP_REQUESTED_DISASSOC</code></td>
            <td><code>27</code></td>
            <td></td>
        </tr><tr id="ReasonCode.NO_SSP_ROAMING_AGREEMENT">
            <td><code>NO_SSP_ROAMING_AGREEMENT</code></td>
            <td><code>28</code></td>
            <td></td>
        </tr><tr id="ReasonCode.BAD_CIPHER_OR_AKM">
            <td><code>BAD_CIPHER_OR_AKM</code></td>
            <td><code>29</code></td>
            <td></td>
        </tr><tr id="ReasonCode.NOT_AUTHORIZED_THIS_LOCATION">
            <td><code>NOT_AUTHORIZED_THIS_LOCATION</code></td>
            <td><code>30</code></td>
            <td></td>
        </tr><tr id="ReasonCode.SERVICE_CHANGE_PRECLUDES_TS">
            <td><code>SERVICE_CHANGE_PRECLUDES_TS</code></td>
            <td><code>31</code></td>
            <td></td>
        </tr><tr id="ReasonCode.UNSPECIFIED_QOS_REASON">
            <td><code>UNSPECIFIED_QOS_REASON</code></td>
            <td><code>32</code></td>
            <td></td>
        </tr><tr id="ReasonCode.NOT_ENOUGH_BANDWIDTH">
            <td><code>NOT_ENOUGH_BANDWIDTH</code></td>
            <td><code>33</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MISSING_ACKS">
            <td><code>MISSING_ACKS</code></td>
            <td><code>34</code></td>
            <td></td>
        </tr><tr id="ReasonCode.EXCEEDED_TXOP">
            <td><code>EXCEEDED_TXOP</code></td>
            <td><code>35</code></td>
            <td></td>
        </tr><tr id="ReasonCode.STA_LEAVING">
            <td><code>STA_LEAVING</code></td>
            <td><code>36</code></td>
            <td></td>
        </tr><tr id="ReasonCode.END_TS_BA_DLS">
            <td><code>END_TS_BA_DLS</code></td>
            <td><code>37</code></td>
            <td></td>
        </tr><tr id="ReasonCode.UNKNOWN_TS_BA">
            <td><code>UNKNOWN_TS_BA</code></td>
            <td><code>38</code></td>
            <td></td>
        </tr><tr id="ReasonCode.TIMEOUT">
            <td><code>TIMEOUT</code></td>
            <td><code>39</code></td>
            <td></td>
        </tr><tr id="ReasonCode.PEERKEY_MISMATCH">
            <td><code>PEERKEY_MISMATCH</code></td>
            <td><code>45</code></td>
            <td></td>
        </tr><tr id="ReasonCode.PEER_INITIATED">
            <td><code>PEER_INITIATED</code></td>
            <td><code>46</code></td>
            <td></td>
        </tr><tr id="ReasonCode.AP_INITIATED">
            <td><code>AP_INITIATED</code></td>
            <td><code>47</code></td>
            <td></td>
        </tr><tr id="ReasonCode.REASON_INVALID_FT_ACTION_FRAME_COUNT">
            <td><code>REASON_INVALID_FT_ACTION_FRAME_COUNT</code></td>
            <td><code>48</code></td>
            <td></td>
        </tr><tr id="ReasonCode.REASON_INVALID_PMKID">
            <td><code>REASON_INVALID_PMKID</code></td>
            <td><code>49</code></td>
            <td></td>
        </tr><tr id="ReasonCode.REASON_INVALID_MDE">
            <td><code>REASON_INVALID_MDE</code></td>
            <td><code>50</code></td>
            <td></td>
        </tr><tr id="ReasonCode.REASON_INVALID_FTE">
            <td><code>REASON_INVALID_FTE</code></td>
            <td><code>51</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_PEERING_CANCELED">
            <td><code>MESH_PEERING_CANCELED</code></td>
            <td><code>52</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_MAX_PEERS">
            <td><code>MESH_MAX_PEERS</code></td>
            <td><code>53</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_CONFIGURATION_POLICY_VIOLATION">
            <td><code>MESH_CONFIGURATION_POLICY_VIOLATION</code></td>
            <td><code>54</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_CLOSE_RCVD">
            <td><code>MESH_CLOSE_RCVD</code></td>
            <td><code>55</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_MAX_RETRIES">
            <td><code>MESH_MAX_RETRIES</code></td>
            <td><code>56</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_CONFIRM_TIMEOUT">
            <td><code>MESH_CONFIRM_TIMEOUT</code></td>
            <td><code>57</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_INVALID_GTK">
            <td><code>MESH_INVALID_GTK</code></td>
            <td><code>58</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_INCONSISTENT_PARAMETERS">
            <td><code>MESH_INCONSISTENT_PARAMETERS</code></td>
            <td><code>59</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_INVALID_SECURITY_CAPABILITY">
            <td><code>MESH_INVALID_SECURITY_CAPABILITY</code></td>
            <td><code>60</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_PATH_ERROR_NO_PROXY_INFORMATION">
            <td><code>MESH_PATH_ERROR_NO_PROXY_INFORMATION</code></td>
            <td><code>61</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_PATH_ERROR_NO_FORWARDING_INFORMATION">
            <td><code>MESH_PATH_ERROR_NO_FORWARDING_INFORMATION</code></td>
            <td><code>62</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_PATH_ERROR_DESTINATION_UNREACHABLE">
            <td><code>MESH_PATH_ERROR_DESTINATION_UNREACHABLE</code></td>
            <td><code>63</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MAC_ADDRESS_ALREADY_EXISTS_IN_MBSS">
            <td><code>MAC_ADDRESS_ALREADY_EXISTS_IN_MBSS</code></td>
            <td><code>64</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_CHANNEL_SWITCH_REGULATORY_REQUIREMENTS">
            <td><code>MESH_CHANNEL_SWITCH_REGULATORY_REQUIREMENTS</code></td>
            <td><code>65</code></td>
            <td></td>
        </tr><tr id="ReasonCode.MESH_CHANNEL_SWITCH_UNSPECIFIED">
            <td><code>MESH_CHANNEL_SWITCH_UNSPECIFIED</code></td>
            <td><code>66</code></td>
            <td></td>
        </tr></table>

### ScanResultCodes {#ScanResultCodes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#157)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ScanResultCodes.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="ScanResultCodes.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="ScanResultCodes.INVALID_ARGS">
            <td><code>INVALID_ARGS</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="ScanResultCodes.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### ScanTypes {#ScanTypes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#26)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ScanTypes.ACTIVE">
            <td><code>ACTIVE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="ScanTypes.PASSIVE">
            <td><code>PASSIVE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### StartResultCodes {#StartResultCodes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#539)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StartResultCodes.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="StartResultCodes.BSS_ALREADY_STARTED_OR_JOINED">
            <td><code>BSS_ALREADY_STARTED_OR_JOINED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="StartResultCodes.RESET_REQUIRED_BEFORE_START">
            <td><code>RESET_REQUIRED_BEFORE_START</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="StartResultCodes.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="StartResultCodes.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>

### StopResultCodes {#StopResultCodes}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#557)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StopResultCodes.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="StopResultCodes.BSS_ALREADY_STOPPED">
            <td><code>BSS_ALREADY_STOPPED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="StopResultCodes.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>







## **BITS**

### MgmtFrameCaptureFlags {#MgmtFrameCaptureFlags}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.mlme/wlan_mlme_ext.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme_ext.fidl#94)*

<p>Bits used to request management frame subtypes to be captured. Also used in
StartCaptureFramesResponse to indicate what management frames are supported.</p>
<p>These values are set at <code>1 &lt;&lt; MgmtFrameSubtypeValue</code>
See IEEE Std 802.11-2016, 9.2.4.1.3, for value of each management frame subtype</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MgmtFrameCaptureFlags.ASSOC_REQ">
            <td>ASSOC_REQ</td>
            <td>1</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.ASSOC_RESP">
            <td>ASSOC_RESP</td>
            <td>2</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.REASSOC_REQ">
            <td>REASSOC_REQ</td>
            <td>4</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.REASSOC_RESP">
            <td>REASSOC_RESP</td>
            <td>8</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.PROBE_REQ">
            <td>PROBE_REQ</td>
            <td>16</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.PROBE_RESP">
            <td>PROBE_RESP</td>
            <td>32</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.TIMING_AD">
            <td>TIMING_AD</td>
            <td>64</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.BEACON">
            <td>BEACON</td>
            <td>256</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.ATIM">
            <td>ATIM</td>
            <td>512</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.DISASSOC">
            <td>DISASSOC</td>
            <td>1024</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.AUTH">
            <td>AUTH</td>
            <td>2048</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.DEAUTH">
            <td>DEAUTH</td>
            <td>4096</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.ACTION">
            <td>ACTION</td>
            <td>8192</td>
            <td></td>
        </tr><tr id="MgmtFrameCaptureFlags.ACTION_NO_ACK">
            <td>ACTION_NO_ACK</td>
            <td>16384</td>
            <td></td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="HT_CAP_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#58">HT_CAP_LEN</a></td>
            <td>
                    <code>26</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="HT_OP_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#60">HT_OP_LEN</a></td>
            <td>
                    <code>22</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="RATES_MAX_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#71">RATES_MAX_LEN</a></td>
            <td>
                    <code>22</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="VHT_CAP_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#62">VHT_CAP_LEN</a></td>
            <td>
                    <code>12</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="VHT_OP_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#64">VHT_OP_LEN</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="WMM_PARAM_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#78">WMM_PARAM_LEN</a></td>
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
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#478">countryEnvironAll</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="countryEnvironIndoor">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#480">countryEnvironIndoor</a></td>
            <td>
                    <code>73</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="countryEnvironNonCountry">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#481">countryEnvironNonCountry</a></td>
            <td>
                    <code>88</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="countryEnvironOutdoor">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#479">countryEnvironOutdoor</a></td>
            <td>
                    <code>79</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CapabilityInfo">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#55">CapabilityInfo</a></td>
            <td>
                <code>uint16</code></td>
            <td></td>
        </tr><tr id="QosInfo">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.wlan.mlme/wlan_mlme.fidl#83">QosInfo</a></td>
            <td>
                <code>uint8</code></td>
            <td><p>WFA WMM v1.2, 2.2.1</p>
</td>
        </tr></table>

