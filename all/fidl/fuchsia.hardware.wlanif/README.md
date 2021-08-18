<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.wlanif



## **PROTOCOLS**

## WlanifImpl {#WlanifImpl}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=700)*



### AssocReq {#WlanifImpl.AssocReq}



#### Request {#WlanifImpl.AssocReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifAssocReq'>WlanifAssocReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.AssocReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### AssocResp {#WlanifImpl.AssocResp}



#### Request {#WlanifImpl.AssocResp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifAssocResp'>WlanifAssocResp</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.AssocResp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### AuthReq {#WlanifImpl.AuthReq}



#### Request {#WlanifImpl.AuthReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifAuthReq'>WlanifAuthReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.AuthReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### AuthResp {#WlanifImpl.AuthResp}



#### Request {#WlanifImpl.AuthResp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifAuthResp'>WlanifAuthResp</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.AuthResp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### DataQueueTx {#WlanifImpl.DataQueueTx}



#### Request {#WlanifImpl.DataQueueTx_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>netbuf</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#EthernetNetbuf'>EthernetNetbuf</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.DataQueueTx_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>netbuf</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#EthernetNetbuf'>EthernetNetbuf</a></code>
            </td>
        </tr></table>

### DeauthReq {#WlanifImpl.DeauthReq}



#### Request {#WlanifImpl.DeauthReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifDeauthReq'>WlanifDeauthReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.DeauthReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### DelKeysReq {#WlanifImpl.DelKeysReq}



#### Request {#WlanifImpl.DelKeysReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifDelKeysReq'>WlanifDelKeysReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.DelKeysReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### DisassocReq {#WlanifImpl.DisassocReq}



#### Request {#WlanifImpl.DisassocReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifDisassocReq'>WlanifDisassocReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.DisassocReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### EapolReq {#WlanifImpl.EapolReq}



#### Request {#WlanifImpl.EapolReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifEapolReq'>WlanifEapolReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.EapolReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### JoinReq {#WlanifImpl.JoinReq}



#### Request {#WlanifImpl.JoinReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifJoinReq'>WlanifJoinReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.JoinReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Query {#WlanifImpl.Query}



#### Request {#WlanifImpl.Query_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#WlanifImpl.Query_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#WlanifQueryInfo'>WlanifQueryInfo</a></code>
            </td>
        </tr></table>

### ResetReq {#WlanifImpl.ResetReq}



#### Request {#WlanifImpl.ResetReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifResetReq'>WlanifResetReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.ResetReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SaeFrameTx {#WlanifImpl.SaeFrameTx}



#### Request {#WlanifImpl.SaeFrameTx_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#WlanifSaeFrame'>WlanifSaeFrame</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.SaeFrameTx_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SaeHandshakeResp {#WlanifImpl.SaeHandshakeResp}



#### Request {#WlanifImpl.SaeHandshakeResp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifSaeHandshakeResp'>WlanifSaeHandshakeResp</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.SaeHandshakeResp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetKeysReq {#WlanifImpl.SetKeysReq}



#### Request {#WlanifImpl.SetKeysReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifSetKeysReq'>WlanifSetKeysReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.SetKeysReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetMulticastPromisc {#WlanifImpl.SetMulticastPromisc}



#### Request {#WlanifImpl.SetMulticastPromisc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.SetMulticastPromisc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Start {#WlanifImpl.Start}



#### Request {#WlanifImpl.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ifc</code></td>
            <td>
                <code><a class='link' href='#WlanifImplIfc'>WlanifImplIfc</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.Start_Response}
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

### StartCaptureFrames {#WlanifImpl.StartCaptureFrames}



#### Request {#WlanifImpl.StartCaptureFrames_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifStartCaptureFramesReq'>WlanifStartCaptureFramesReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.StartCaptureFrames_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifStartCaptureFramesResp'>WlanifStartCaptureFramesResp</a></code>
            </td>
        </tr></table>

### StartReq {#WlanifImpl.StartReq}



#### Request {#WlanifImpl.StartReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifStartReq'>WlanifStartReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.StartReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### StartScan {#WlanifImpl.StartScan}



#### Request {#WlanifImpl.StartScan_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifScanReq'>WlanifScanReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.StartScan_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### StatsQueryReq {#WlanifImpl.StatsQueryReq}



#### Request {#WlanifImpl.StatsQueryReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#WlanifImpl.StatsQueryReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Stop {#WlanifImpl.Stop}



#### Request {#WlanifImpl.Stop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#WlanifImpl.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### StopCaptureFrames {#WlanifImpl.StopCaptureFrames}



#### Request {#WlanifImpl.StopCaptureFrames_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#WlanifImpl.StopCaptureFrames_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### StopReq {#WlanifImpl.StopReq}



#### Request {#WlanifImpl.StopReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#WlanifStopReq'>WlanifStopReq</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImpl.StopReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### WmmStatusReq {#WlanifImpl.WmmStatusReq}



#### Request {#WlanifImpl.WmmStatusReq_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#WlanifImpl.WmmStatusReq_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## WlanifImplIfc {#WlanifImplIfc}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=615)*



### AssocConf {#WlanifImplIfc.AssocConf}



#### Request {#WlanifImplIfc.AssocConf_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifAssocConfirm'>WlanifAssocConfirm</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.AssocConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### AssocInd {#WlanifImplIfc.AssocInd}



#### Request {#WlanifImplIfc.AssocInd_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifAssocInd'>WlanifAssocInd</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.AssocInd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### AuthConf {#WlanifImplIfc.AuthConf}



#### Request {#WlanifImplIfc.AuthConf_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifAuthConfirm'>WlanifAuthConfirm</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.AuthConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### AuthInd {#WlanifImplIfc.AuthInd}



#### Request {#WlanifImplIfc.AuthInd_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifAuthInd'>WlanifAuthInd</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.AuthInd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### DataRecv {#WlanifImplIfc.DataRecv}



#### Request {#WlanifImplIfc.DataRecv_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.DataRecv_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### DeauthConf {#WlanifImplIfc.DeauthConf}



#### Request {#WlanifImplIfc.DeauthConf_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifDeauthConfirm'>WlanifDeauthConfirm</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.DeauthConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### DeauthInd {#WlanifImplIfc.DeauthInd}



#### Request {#WlanifImplIfc.DeauthInd_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#WlanifDeauthIndication'>WlanifDeauthIndication</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.DeauthInd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### DisassocConf {#WlanifImplIfc.DisassocConf}



#### Request {#WlanifImplIfc.DisassocConf_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifDisassocConfirm'>WlanifDisassocConfirm</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.DisassocConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### DisassocInd {#WlanifImplIfc.DisassocInd}



#### Request {#WlanifImplIfc.DisassocInd_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#WlanifDisassocIndication'>WlanifDisassocIndication</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.DisassocInd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### EapolConf {#WlanifImplIfc.EapolConf}



#### Request {#WlanifImplIfc.EapolConf_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifEapolConfirm'>WlanifEapolConfirm</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.EapolConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### EapolInd {#WlanifImplIfc.EapolInd}



#### Request {#WlanifImplIfc.EapolInd_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#WlanifEapolIndication'>WlanifEapolIndication</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.EapolInd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### JoinConf {#WlanifImplIfc.JoinConf}



#### Request {#WlanifImplIfc.JoinConf_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifJoinConfirm'>WlanifJoinConfirm</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.JoinConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnChannelSwitch {#WlanifImplIfc.OnChannelSwitch}



#### Request {#WlanifImplIfc.OnChannelSwitch_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#WlanifChannelSwitchInfo'>WlanifChannelSwitchInfo</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.OnChannelSwitch_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnPmkAvailable {#WlanifImplIfc.OnPmkAvailable}



#### Request {#WlanifImplIfc.OnPmkAvailable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#WlanifPmkInfo'>WlanifPmkInfo</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.OnPmkAvailable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnScanEnd {#WlanifImplIfc.OnScanEnd}



#### Request {#WlanifImplIfc.OnScanEnd_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>end</code></td>
            <td>
                <code><a class='link' href='#WlanifScanEnd'>WlanifScanEnd</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.OnScanEnd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnScanResult {#WlanifImplIfc.OnScanResult}



#### Request {#WlanifImplIfc.OnScanResult_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#WlanifScanResult'>WlanifScanResult</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.OnScanResult_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnWmmStatusResp {#WlanifImplIfc.OnWmmStatusResp}



#### Request {#WlanifImplIfc.OnWmmStatusResp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>wmm_params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.wlan.info/'>fuchsia.hardware.wlan.info</a>/<a class='link' href='../fuchsia.hardware.wlan.info/#WlanWmmParams'>WlanWmmParams</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.OnWmmStatusResp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### RelayCapturedFrame {#WlanifImplIfc.RelayCapturedFrame}



#### Request {#WlanifImplIfc.RelayCapturedFrame_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#WlanifCapturedFrameResult'>WlanifCapturedFrameResult</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.RelayCapturedFrame_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SaeFrameRx {#WlanifImplIfc.SaeFrameRx}



#### Request {#WlanifImplIfc.SaeFrameRx_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#WlanifSaeFrame'>WlanifSaeFrame</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.SaeFrameRx_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SaeHandshakeInd {#WlanifImplIfc.SaeHandshakeInd}



#### Request {#WlanifImplIfc.SaeHandshakeInd_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#WlanifSaeHandshakeInd'>WlanifSaeHandshakeInd</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.SaeHandshakeInd_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SignalReport {#WlanifImplIfc.SignalReport}



#### Request {#WlanifImplIfc.SignalReport_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#WlanifSignalReportIndication'>WlanifSignalReportIndication</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.SignalReport_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### StartConf {#WlanifImplIfc.StartConf}



#### Request {#WlanifImplIfc.StartConf_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifStartConfirm'>WlanifStartConfirm</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.StartConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### StatsQueryResp {#WlanifImplIfc.StatsQueryResp}



#### Request {#WlanifImplIfc.StatsQueryResp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifStatsQueryResponse'>WlanifStatsQueryResponse</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.StatsQueryResp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### StopConf {#WlanifImplIfc.StopConf}



#### Request {#WlanifImplIfc.StopConf_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanifStopConfirm'>WlanifStopConfirm</a></code>
            </td>
        </tr></table>


#### Response {#WlanifImplIfc.StopConf_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### DeleteKeyDescriptor  {#DeleteKeyDescriptor data-text="DeleteKeyDescriptor"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=150)*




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
                <code><a class='link' href='../fuchsia.hardware.wlan.info/'>fuchsia.hardware.wlan.info</a>/<a class='link' href='../fuchsia.hardware.wlan.info/#WlanKeyType'>WlanKeyType</a></code>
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

### SetKeyDescriptor  {#SetKeyDescriptor data-text="SetKeyDescriptor"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=133)*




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
                <code><a class='link' href='../fuchsia.hardware.wlan.info/'>fuchsia.hardware.wlan.info</a>/<a class='link' href='../fuchsia.hardware.wlan.info/#WlanKeyType'>WlanKeyType</a></code>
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

### WlanifAntennaId  {#WlanifAntennaId data-text="WlanifAntennaId"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=450)*

<p>Identifier for antenna.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifAntennaId.freq">
            <td><code>freq</code></td>
            <td>
                <code><a class='link' href='#WlanifAntennaFreq'>WlanifAntennaFreq</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAntennaId.index">
            <td><code>index</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>0 indexed antenna number of freq.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanifApMlmeStats  {#WlanifApMlmeStats data-text="WlanifApMlmeStats"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=577)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifApMlmeStats.not_used">
            <td><code>not_used</code></td>
            <td>
                <code><a class='link' href='#WlanifPacketCounter'>WlanifPacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifAssocConfirm  {#WlanifAssocConfirm data-text="WlanifAssocConfirm"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=287)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifAssocConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#WlanAssocResult'>WlanAssocResult</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocConfirm.association_id">
            <td><code>association_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocConfirm.wmm_param_present">
            <td><code>wmm_param_present</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocConfirm.wmm_param">
            <td><code>wmm_param</code></td>
            <td>
                <code>uint8[18]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifAssocInd  {#WlanifAssocInd data-text="WlanifAssocInd"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=97)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifAssocInd.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocInd.listen_interval">
            <td><code>listen_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocInd.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#CSsid'>CSsid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocInd.rsne_len">
            <td><code>rsne_len</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocInd.rsne">
            <td><code>rsne</code></td>
            <td>
                <code>uint8[255]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocInd.vendor_ie_len">
            <td><code>vendor_ie_len</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocInd.vendor_ie">
            <td><code>vendor_ie</code></td>
            <td>
                <code>uint8[510]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifAssocReq  {#WlanifAssocReq data-text="WlanifAssocReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=89)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifAssocReq.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocReq.rsne_len">
            <td><code>rsne_len</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocReq.rsne">
            <td><code>rsne</code></td>
            <td>
                <code>uint8[255]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocReq.vendor_ie_len">
            <td><code>vendor_ie_len</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocReq.vendor_ie">
            <td><code>vendor_ie</code></td>
            <td>
                <code>uint8[510]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifAssocResp  {#WlanifAssocResp data-text="WlanifAssocResp"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=294)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifAssocResp.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocResp.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#WlanAssocResult'>WlanAssocResult</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAssocResp.association_id">
            <td><code>association_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifAuthConfirm  {#WlanifAuthConfirm data-text="WlanifAuthConfirm"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=252)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifAuthConfirm.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAuthConfirm.auth_type">
            <td><code>auth_type</code></td>
            <td>
                <code><a class='link' href='#WlanAuthType'>WlanAuthType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAuthConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#WlanAuthResult'>WlanAuthResult</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifAuthInd  {#WlanifAuthInd data-text="WlanifAuthInd"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=79)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifAuthInd.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAuthInd.auth_type">
            <td><code>auth_type</code></td>
            <td>
                <code><a class='link' href='#WlanAuthType'>WlanAuthType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifAuthReq  {#WlanifAuthReq data-text="WlanifAuthReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=69)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifAuthReq.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAuthReq.auth_type">
            <td><code>auth_type</code></td>
            <td>
                <code><a class='link' href='#WlanAuthType'>WlanAuthType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAuthReq.auth_failure_timeout">
            <td><code>auth_failure_timeout</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAuthReq.sae_password">
            <td><code>sae_password</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifAuthResp  {#WlanifAuthResp data-text="WlanifAuthResp"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=258)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifAuthResp.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifAuthResp.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#WlanAuthResult'>WlanAuthResult</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifBandCapabilities  {#WlanifBandCapabilities data-text="WlanifBandCapabilities"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=361)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifBandCapabilities.band_id">
            <td><code>band_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Values from enum Band (WLAN_BAND_*)</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifBandCapabilities.num_rates">
            <td><code>num_rates</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifBandCapabilities.rates">
            <td><code>rates</code></td>
            <td>
                <code>uint16[12]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifBandCapabilities.base_frequency">
            <td><code>base_frequency</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifBandCapabilities.num_channels">
            <td><code>num_channels</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifBandCapabilities.channels">
            <td><code>channels</code></td>
            <td>
                <code>uint8[64]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifBandCapabilities.ht_supported">
            <td><code>ht_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifBandCapabilities.ht_caps">
            <td><code>ht_caps</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.ieee80211/'>ddk.hw.wlan.ieee80211</a>/<a class='link' href='../ddk.hw.wlan.ieee80211/#Ieee80211HtCapabilities'>Ieee80211HtCapabilities</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifBandCapabilities.vht_supported">
            <td><code>vht_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifBandCapabilities.vht_caps">
            <td><code>vht_caps</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.ieee80211/'>ddk.hw.wlan.ieee80211</a>/<a class='link' href='../ddk.hw.wlan.ieee80211/#Ieee80211VhtCapabilities'>Ieee80211VhtCapabilities</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifCapturedFrameResult  {#WlanifCapturedFrameResult data-text="WlanifCapturedFrameResult"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=600)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifCapturedFrameResult.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifChannelSwitchInfo  {#WlanifChannelSwitchInfo data-text="WlanifChannelSwitchInfo"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=604)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifChannelSwitchInfo.new_channel">
            <td><code>new_channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifClientMlmeStats  {#WlanifClientMlmeStats data-text="WlanifClientMlmeStats"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=559)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifClientMlmeStats.svc_msg">
            <td><code>svc_msg</code></td>
            <td>
                <code><a class='link' href='#WlanifPacketCounter'>WlanifPacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifClientMlmeStats.data_frame">
            <td><code>data_frame</code></td>
            <td>
                <code><a class='link' href='#WlanifPacketCounter'>WlanifPacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifClientMlmeStats.mgmt_frame">
            <td><code>mgmt_frame</code></td>
            <td>
                <code><a class='link' href='#WlanifPacketCounter'>WlanifPacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifClientMlmeStats.tx_frame">
            <td><code>tx_frame</code></td>
            <td>
                <code><a class='link' href='#WlanifPacketCounter'>WlanifPacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifClientMlmeStats.rx_frame">
            <td><code>rx_frame</code></td>
            <td>
                <code><a class='link' href='#WlanifPacketCounter'>WlanifPacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifClientMlmeStats.assoc_data_rssi">
            <td><code>assoc_data_rssi</code></td>
            <td>
                <code><a class='link' href='#WlanifRssiStats'>WlanifRssiStats</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifClientMlmeStats.beacon_rssi">
            <td><code>beacon_rssi</code></td>
            <td>
                <code><a class='link' href='#WlanifRssiStats'>WlanifRssiStats</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifClientMlmeStats.noise_floor_histograms">
            <td><code>noise_floor_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanifNoiseFloorHistogram'>WlanifNoiseFloorHistogram</a>&gt;[8]</code>
            </td>
            <td><p>Noise floor histogram(s).</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifClientMlmeStats.rssi_histograms">
            <td><code>rssi_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanifRssiHistogram'>WlanifRssiHistogram</a>&gt;[8]</code>
            </td>
            <td><p>Received signal strength indicator (RSSI) histogram(s).</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifClientMlmeStats.rx_rate_index_histograms">
            <td><code>rx_rate_index_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanifRxRateIndexHistogram'>WlanifRxRateIndexHistogram</a>&gt;[8]</code>
            </td>
            <td><p>Received rate index histogram(s).</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifClientMlmeStats.snr_histograms">
            <td><code>snr_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanifSnrHistogram'>WlanifSnrHistogram</a>&gt;[8]</code>
            </td>
            <td><p>Signal to noise ratio (SNR) histogram(s).</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanifCounter  {#WlanifCounter data-text="WlanifCounter"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=394)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifCounter.count">
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifCounter.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifDeauthConfirm  {#WlanifDeauthConfirm data-text="WlanifDeauthConfirm"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=263)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifDeauthConfirm.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifDeauthIndication  {#WlanifDeauthIndication data-text="WlanifDeauthIndication"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=267)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifDeauthIndication.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifDeauthIndication.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.ieee80211/'>ddk.hw.wlan.ieee80211</a>/<a class='link' href='../ddk.hw.wlan.ieee80211/#ReasonCode'>ReasonCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifDeauthIndication.locally_initiated">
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

### WlanifDeauthReq  {#WlanifDeauthReq data-text="WlanifDeauthReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=84)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifDeauthReq.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifDeauthReq.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.ieee80211/'>ddk.hw.wlan.ieee80211</a>/<a class='link' href='../ddk.hw.wlan.ieee80211/#ReasonCode'>ReasonCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifDelKeysReq  {#WlanifDelKeysReq data-text="WlanifDelKeysReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=156)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifDelKeysReq.num_keys">
            <td><code>num_keys</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifDelKeysReq.keylist">
            <td><code>keylist</code></td>
            <td>
                <code>[4]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifDisassocConfirm  {#WlanifDisassocConfirm data-text="WlanifDisassocConfirm"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=300)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifDisassocConfirm.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifDisassocIndication  {#WlanifDisassocIndication data-text="WlanifDisassocIndication"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=304)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifDisassocIndication.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifDisassocIndication.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.ieee80211/'>ddk.hw.wlan.ieee80211</a>/<a class='link' href='../ddk.hw.wlan.ieee80211/#ReasonCode'>ReasonCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifDisassocIndication.locally_initiated">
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

### WlanifDisassocReq  {#WlanifDisassocReq data-text="WlanifDisassocReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=107)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifDisassocReq.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifDisassocReq.reason_code">
            <td><code>reason_code</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifDispatcherStats  {#WlanifDispatcherStats data-text="WlanifDispatcherStats"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=408)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifDispatcherStats.any_packet">
            <td><code>any_packet</code></td>
            <td>
                <code><a class='link' href='#WlanifPacketCounter'>WlanifPacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifDispatcherStats.mgmt_frame">
            <td><code>mgmt_frame</code></td>
            <td>
                <code><a class='link' href='#WlanifPacketCounter'>WlanifPacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifDispatcherStats.ctrl_frame">
            <td><code>ctrl_frame</code></td>
            <td>
                <code><a class='link' href='#WlanifPacketCounter'>WlanifPacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifDispatcherStats.data_frame">
            <td><code>data_frame</code></td>
            <td>
                <code><a class='link' href='#WlanifPacketCounter'>WlanifPacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifEapolConfirm  {#WlanifEapolConfirm data-text="WlanifEapolConfirm"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=338)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifEapolConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#WlanEapolResult'>WlanEapolResult</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifEapolConfirm.dst_addr">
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

### WlanifEapolIndication  {#WlanifEapolIndication data-text="WlanifEapolIndication"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=351)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifEapolIndication.src_addr">
            <td><code>src_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifEapolIndication.dst_addr">
            <td><code>dst_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifEapolIndication.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifEapolReq  {#WlanifEapolReq data-text="WlanifEapolReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=161)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifEapolReq.src_addr">
            <td><code>src_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifEapolReq.dst_addr">
            <td><code>dst_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifEapolReq.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifHistBucket  {#WlanifHistBucket data-text="WlanifHistBucket"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=421)*

<p>Histogram bucket.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifHistBucket.bucket_index">
            <td><code>bucket_index</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Index into a lookup table for each histogram type. The lookup table for each type is
described below in the comments for each type.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifHistBucket.num_samples">
            <td><code>num_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The count of samples in the bucket.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanifJoinConfirm  {#WlanifJoinConfirm data-text="WlanifJoinConfirm"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=239)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifJoinConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#WlanJoinResult'>WlanJoinResult</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifJoinReq  {#WlanifJoinReq data-text="WlanifJoinReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=54)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifJoinReq.selected_bss">
            <td><code>selected_bss</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#BssDescription'>BssDescription</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifJoinReq.join_failure_timeout">
            <td><code>join_failure_timeout</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifJoinReq.nav_sync_delay">
            <td><code>nav_sync_delay</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifJoinReq.num_op_rates">
            <td><code>num_op_rates</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifJoinReq.op_rates">
            <td><code>op_rates</code></td>
            <td>
                <code>uint8[12]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifMlmeStats  {#WlanifMlmeStats data-text="WlanifMlmeStats"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=586)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifMlmeStats.tag">
            <td><code>tag</code></td>
            <td>
                <code><a class='link' href='#WlanifMlmeStatsType'>WlanifMlmeStatsType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifMlmeStats.stats">
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='#StatsUnion'>StatsUnion</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifNoiseFloorHistogram  {#WlanifNoiseFloorHistogram data-text="WlanifNoiseFloorHistogram"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=464)*

<p>Histogram for noise floor samples.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifNoiseFloorHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#WlanifHistScope'>WlanifHistScope</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifNoiseFloorHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#WlanifAntennaId'>WlanifAntennaId</a></code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifNoiseFloorHistogram.noise_floor_samples">
            <td><code>noise_floor_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanifHistBucket'>WlanifHistBucket</a>&gt;[255]</code>
            </td>
            <td><p>Sparse histogram of noise floor of current channel in dBm. Each sample's bucket_index is an
index into this list of dBm values: [-255, -254, ... -1]. For example, if
noise_floor_samples contains a WlanifHistBucket with bucket_index = 165 and num_samples =
50, that means there were 50 frames counted that had a noise floor of -90 dBm.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifNoiseFloorHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>

</td>
            <td>0</td>
        </tr>
</table>

### WlanifPacketCounter  {#WlanifPacketCounter data-text="WlanifPacketCounter"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=399)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifPacketCounter.in">
            <td><code>in</code></td>
            <td>
                <code><a class='link' href='#WlanifCounter'>WlanifCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifPacketCounter.out">
            <td><code>out</code></td>
            <td>
                <code><a class='link' href='#WlanifCounter'>WlanifCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifPacketCounter.drop">
            <td><code>drop</code></td>
            <td>
                <code><a class='link' href='#WlanifCounter'>WlanifCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifPacketCounter.in_bytes">
            <td><code>in_bytes</code></td>
            <td>
                <code><a class='link' href='#WlanifCounter'>WlanifCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifPacketCounter.out_bytes">
            <td><code>out_bytes</code></td>
            <td>
                <code><a class='link' href='#WlanifCounter'>WlanifCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifPacketCounter.drop_bytes">
            <td><code>drop_bytes</code></td>
            <td>
                <code><a class='link' href='#WlanifCounter'>WlanifCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifPmkInfo  {#WlanifPmkInfo data-text="WlanifPmkInfo"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=608)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifPmkInfo.pmk">
            <td><code>pmk</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifPmkInfo.pmkid">
            <td><code>pmkid</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifQueryInfo  {#WlanifQueryInfo data-text="WlanifQueryInfo"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=382)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifQueryInfo.mac_addr">
            <td><code>mac_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifQueryInfo.role">
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.wlaninfo/'>ddk.hw.wlan.wlaninfo</a>/<a class='link' href='../ddk.hw.wlan.wlaninfo/#WlanInfoMacRole'>WlanInfoMacRole</a></code>
            </td>
            <td><p>WLAN_MAC_ROLE_*</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifQueryInfo.features">
            <td><code>features</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>WLANIF_FEATURE_*</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifQueryInfo.num_bands">
            <td><code>num_bands</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifQueryInfo.bands">
            <td><code>bands</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifQueryInfo.driver_features">
            <td><code>driver_features</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>WLAN_DRIVER_FEATURE_*</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WlanifResetReq  {#WlanifResetReq data-text="WlanifResetReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=112)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifResetReq.sta_address">
            <td><code>sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifResetReq.set_default_mib">
            <td><code>set_default_mib</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifRssiHistogram  {#WlanifRssiHistogram data-text="WlanifRssiHistogram"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=512)*

<p>Histogram for received signal strength indicator (RSSI).</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifRssiHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#WlanifHistScope'>WlanifHistScope</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifRssiHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#WlanifAntennaId'>WlanifAntennaId</a></code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifRssiHistogram.rssi_samples">
            <td><code>rssi_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanifHistBucket'>WlanifHistBucket</a>&gt;[255]</code>
            </td>
            <td><p>Sparse histogram of RSSI of AP in dBm. Each sample's bucket_index is an index
into this list of dBm values: [-255, -254, ... -1]. For example, if rssi_samples
contains a WlanifHistBucket with bucket_index = 225 and num_samples = 50, that means
there were 50 frames counted that had a signal level of -30 dBm.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifRssiHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>

</td>
            <td>0</td>
        </tr>
</table>

### WlanifRssiStats  {#WlanifRssiStats data-text="WlanifRssiStats"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=415)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifRssiStats.hist">
            <td><code>hist</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifRxRateIndexHistogram  {#WlanifRxRateIndexHistogram data-text="WlanifRxRateIndexHistogram"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=478)*

<p>Histogram for received data rate.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifRxRateIndexHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#WlanifHistScope'>WlanifHistScope</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifRxRateIndexHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#WlanifAntennaId'>WlanifAntennaId</a></code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifRxRateIndexHistogram.rx_rate_index_samples">
            <td><code>rx_rate_index_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanifHistBucket'>WlanifHistBucket</a>&gt;[196]</code>
            </td>
            <td><p>Sparse histogram of count of received frames for each rate. Each sample's bucket_index is an
index into this lookup table:
0-3: B-MCS 0-3
4-11: G-MCS 0-7
12-27: N-MCS 0-15 (BW20)
28-43: N-MCS 0-15 (BW40)
44-59: N-MCS 0-15 (BW20:SGI)
60-75: N-MCS 0-15 (BW40:SGI)
76-85: AC-MCS 0-9 (VHT:BW20:NSS1)
86-95: AC-MCS 0-9 (VHT:BW20:NSS2)
96-105: AC-MCS 0-9 (VHT:BW40:NSS1)
106-115: AC-MCS 0-9 (VHT:BW40:NSS2)
116-125: AC-MCS 0-9 (VHT:BW80:NSS1)
126-135: AC-MCS 0-9 (VHT:BW80:NSS2)
136-145: AC-MCS 0-9 (VHT:BW20:NSS1:SGI)
146-155: AC-MCS 0-9 (VHT:BW20:NSS2:SGI)
156-165: AC-MCS 0-9 (VHT:BW40:NSS1:SGI)
166-175: AC-MCS 0-9 (VHT:BW40:NSS2:SGI)
176-185: AC-MCS 0-9 (VHT:BW80:NSS1:SGI)
186-195: AC-MCS 0-9 (VHT:BW80:NSS2:SGI)</p>
<p>For example, if rx_rate_index_samples contains a WlanifHistBucket with bucket_index = 75
and num_samples = 50, that means there were 50 frames counted that had a rate corresponding
to N-MCS 15 (BW40:SGI).</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifRxRateIndexHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>

</td>
            <td>0</td>
        </tr>
</table>

### WlanifSaeFrame  {#WlanifSaeFrame data-text="WlanifSaeFrame"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=175)*

<p>This struct is sent in both directions, containing the information of SAE authentication
frames, sae_fields maps to challenge text, see IEEE Std 802.11-2016, 9.3.3.12.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifSaeFrame.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifSaeFrame.status_code">
            <td><code>status_code</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.ieee80211/'>ddk.hw.wlan.ieee80211</a>/<a class='link' href='../ddk.hw.wlan.ieee80211/#StatusCode'>StatusCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifSaeFrame.seq_num">
            <td><code>seq_num</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifSaeFrame.sae_fields">
            <td><code>sae_fields</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifSaeHandshakeInd  {#WlanifSaeHandshakeInd data-text="WlanifSaeHandshakeInd"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=357)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifSaeHandshakeInd.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifSaeHandshakeResp  {#WlanifSaeHandshakeResp data-text="WlanifSaeHandshakeResp"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=168)*

<p>This struct is sent from SME to wlanif, indicating the result of SAE handshake process.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifSaeHandshakeResp.peer_sta_address">
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifSaeHandshakeResp.status_code">
            <td><code>status_code</code></td>
            <td>
                <code><a class='link' href='../ddk.hw.wlan.ieee80211/'>ddk.hw.wlan.ieee80211</a>/<a class='link' href='../ddk.hw.wlan.ieee80211/#StatusCode'>StatusCode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifScanEnd  {#WlanifScanEnd data-text="WlanifScanEnd"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=228)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifScanEnd.txn_id">
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanEnd.code">
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#WlanScanResult'>WlanScanResult</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifScanReq  {#WlanifScanReq data-text="WlanifScanReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=28)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifScanReq.txn_id">
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanReq.bss_type_selector">
            <td><code>bss_type_selector</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#BssTypeSelector'>BssTypeSelector</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanReq.bssid">
            <td><code>bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanReq.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#CSsid'>CSsid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanReq.scan_type">
            <td><code>scan_type</code></td>
            <td>
                <code><a class='link' href='#WlanScanType'>WlanScanType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanReq.probe_delay">
            <td><code>probe_delay</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanReq.num_channels">
            <td><code>num_channels</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanReq.channel_list">
            <td><code>channel_list</code></td>
            <td>
                <code>uint8[64]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanReq.min_channel_time">
            <td><code>min_channel_time</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanReq.max_channel_time">
            <td><code>max_channel_time</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanReq.num_ssids">
            <td><code>num_ssids</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanReq.ssid_list">
            <td><code>ssid_list</code></td>
            <td>
                <code>[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifScanResult  {#WlanifScanResult data-text="WlanifScanResult"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=214)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifScanResult.txn_id">
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifScanResult.bss">
            <td><code>bss</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#BssDescription'>BssDescription</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifSetKeysReq  {#WlanifSetKeysReq data-text="WlanifSetKeysReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=145)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifSetKeysReq.num_keys">
            <td><code>num_keys</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifSetKeysReq.keylist">
            <td><code>keylist</code></td>
            <td>
                <code>[4]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifSignalReportIndication  {#WlanifSignalReportIndication data-text="WlanifSignalReportIndication"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=346)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifSignalReportIndication.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifSignalReportIndication.snr_db">
            <td><code>snr_db</code></td>
            <td>
                <code>int8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifSnrHistogram  {#WlanifSnrHistogram data-text="WlanifSnrHistogram"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=526)*

<p>Histogram for signal to noise ratio (SNR).</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifSnrHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#WlanifHistScope'>WlanifHistScope</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifSnrHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#WlanifAntennaId'>WlanifAntennaId</a></code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifSnrHistogram.snr_samples">
            <td><code>snr_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanifHistBucket'>WlanifHistBucket</a>&gt;[256]</code>
            </td>
            <td><p>Sparse histogram of signal to noise ratio in dB. Each sample's bucket_index is an index
into this list of dB values: [0, 1, ... 255]. For example, if snr_samples contains a
WlanifHistBucket with value = 60 and num_samples = 50, that means there were 50 frames
counted that had a SNR of 60 dB.</p>

</td>
            <td>No default</td>
        </tr><tr id="WlanifSnrHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>

</td>
            <td>0</td>
        </tr>
</table>

### WlanifStartCaptureFramesReq  {#WlanifStartCaptureFramesReq data-text="WlanifStartCaptureFramesReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=205)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifStartCaptureFramesReq.mgmt_frame_flags">
            <td><code>mgmt_frame_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifStartCaptureFramesResp  {#WlanifStartCaptureFramesResp data-text="WlanifStartCaptureFramesResp"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=209)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifStartCaptureFramesResp.status">
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifStartCaptureFramesResp.supported_mgmt_frames">
            <td><code>supported_mgmt_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifStartConfirm  {#WlanifStartConfirm data-text="WlanifStartConfirm"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=319)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifStartConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#WlanStartResult'>WlanStartResult</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifStartReq  {#WlanifStartReq data-text="WlanifStartReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=117)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifStartReq.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#CSsid'>CSsid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifStartReq.bss_type">
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.internal/'>fuchsia.wlan.internal</a>/<a class='link' href='../fuchsia.wlan.internal/#BssType'>BssType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifStartReq.beacon_period">
            <td><code>beacon_period</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifStartReq.dtim_period">
            <td><code>dtim_period</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifStartReq.channel">
            <td><code>channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifStartReq.rsne_len">
            <td><code>rsne_len</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifStartReq.rsne">
            <td><code>rsne</code></td>
            <td>
                <code>uint8[255]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifStartReq.vendor_ie_len">
            <td><code>vendor_ie_len</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifStartReq.vendor_ie">
            <td><code>vendor_ie</code></td>
            <td>
                <code>uint8[510]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifStats  {#WlanifStats data-text="WlanifStats"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=591)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifStats.dispatcher_stats">
            <td><code>dispatcher_stats</code></td>
            <td>
                <code><a class='link' href='#WlanifDispatcherStats'>WlanifDispatcherStats</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="WlanifStats.mlme_stats">
            <td><code>mlme_stats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanifMlmeStats'>WlanifMlmeStats</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifStatsQueryResponse  {#WlanifStatsQueryResponse data-text="WlanifStatsQueryResponse"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=596)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifStatsQueryResponse.stats">
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='#WlanifStats'>WlanifStats</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifStopConfirm  {#WlanifStopConfirm data-text="WlanifStopConfirm"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=329)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifStopConfirm.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#WlanStopResult'>WlanStopResult</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanifStopReq  {#WlanifStopReq data-text="WlanifStopReq"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=129)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WlanifStopReq.ssid">
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#CSsid'>CSsid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### WlanAssocResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanAssocResult}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=275)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanAssocResult.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="WlanAssocResult.REFUSED_REASON_UNSPECIFIED">
            <td><code>REFUSED_REASON_UNSPECIFIED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanAssocResult.REFUSED_NOT_AUTHENTICATED">
            <td><code>REFUSED_NOT_AUTHENTICATED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="WlanAssocResult.REFUSED_CAPABILITIES_MISMATCH">
            <td><code>REFUSED_CAPABILITIES_MISMATCH</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="WlanAssocResult.REFUSED_EXTERNAL_REASON">
            <td><code>REFUSED_EXTERNAL_REASON</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="WlanAssocResult.REFUSED_AP_OUT_OF_MEMORY">
            <td><code>REFUSED_AP_OUT_OF_MEMORY</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="WlanAssocResult.REFUSED_BASIC_RATES_MISMATCH">
            <td><code>REFUSED_BASIC_RATES_MISMATCH</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="WlanAssocResult.REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED">
            <td><code>REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="WlanAssocResult.REFUSED_TEMPORARILY">
            <td><code>REFUSED_TEMPORARILY</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr></table>

### WlanAuthResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanAuthResult}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=243)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanAuthResult.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="WlanAuthResult.REFUSED">
            <td><code>REFUSED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanAuthResult.ANTI_CLOGGING_TOKEN_REQUIRED">
            <td><code>ANTI_CLOGGING_TOKEN_REQUIRED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="WlanAuthResult.FINITE_CYCLIC_GROUP_NOT_SUPPORTED">
            <td><code>FINITE_CYCLIC_GROUP_NOT_SUPPORTED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="WlanAuthResult.REJECTED">
            <td><code>REJECTED</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="WlanAuthResult.FAILURE_TIMEOUT">
            <td><code>FAILURE_TIMEOUT</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>

### WlanAuthType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanAuthType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=62)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanAuthType.OPEN_SYSTEM">
            <td><code>OPEN_SYSTEM</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanAuthType.SHARED_KEY">
            <td><code>SHARED_KEY</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="WlanAuthType.FAST_BSS_TRANSITION">
            <td><code>FAST_BSS_TRANSITION</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="WlanAuthType.SAE">
            <td><code>SAE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### WlanEapolResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanEapolResult}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=333)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanEapolResult.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="WlanEapolResult.TRANSMISSION_FAILURE">
            <td><code>TRANSMISSION_FAILURE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### WlanJoinResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanJoinResult}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=233)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanJoinResult.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="WlanJoinResult.FAILURE_TIMEOUT">
            <td><code>FAILURE_TIMEOUT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanJoinResult.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### WlanMgmtCaptureFlag [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanMgmtCaptureFlag}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=187)*

<p>Bits used to request management frame subtypes to be captured. Also used by driver to indicate
which management frame subtypes are supported for capture.</p>
<p>These values are set at <code>1 &lt;&lt; MgmtFrameSubtypeValue</code>
See IEEE Std 802.11-2016, 9.2.4.1.3, for value of each management frame subtype</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanMgmtCaptureFlag.ASSOC_REQ">
            <td><code>ASSOC_REQ</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.ASSOC_RESP">
            <td><code>ASSOC_RESP</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.REASSOC_REQ">
            <td><code>REASSOC_REQ</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.REASSOC_RESP">
            <td><code>REASSOC_RESP</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.PROBE_REQ">
            <td><code>PROBE_REQ</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.PROBE_RESP">
            <td><code>PROBE_RESP</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.TIMING_AD">
            <td><code>TIMING_AD</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.BEACON">
            <td><code>BEACON</code></td>
            <td><code>256</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.ATIM">
            <td><code>ATIM</code></td>
            <td><code>512</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.DISASSOC">
            <td><code>DISASSOC</code></td>
            <td><code>1024</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.AUTH">
            <td><code>AUTH</code></td>
            <td><code>2048</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.DEAUTH">
            <td><code>DEAUTH</code></td>
            <td><code>4096</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.ACTION">
            <td><code>ACTION</code></td>
            <td><code>8192</code></td>
            <td>
</td>
        </tr><tr id="WlanMgmtCaptureFlag.ACTION_NO_ACK">
            <td><code>ACTION_NO_ACK</code></td>
            <td><code>16384</code></td>
            <td>
</td>
        </tr></table>

### WlanScanResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanScanResult}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=219)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanScanResult.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="WlanScanResult.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanScanResult.INVALID_ARGS">
            <td><code>INVALID_ARGS</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="WlanScanResult.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="WlanScanResult.SHOULD_WAIT">
            <td><code>SHOULD_WAIT</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="WlanScanResult.CANCELED_BY_DRIVER_OR_FIRMWARE">
            <td><code>CANCELED_BY_DRIVER_OR_FIRMWARE</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>

### WlanScanType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanScanType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanScanType.ACTIVE">
            <td><code>ACTIVE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanScanType.PASSIVE">
            <td><code>PASSIVE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### WlanStartResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanStartResult}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=312)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanStartResult.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="WlanStartResult.BSS_ALREADY_STARTED_OR_JOINED">
            <td><code>BSS_ALREADY_STARTED_OR_JOINED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanStartResult.RESET_REQUIRED_BEFORE_START">
            <td><code>RESET_REQUIRED_BEFORE_START</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="WlanStartResult.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### WlanStopResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanStopResult}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=323)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanStopResult.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="WlanStopResult.BSS_ALREADY_STOPPED">
            <td><code>BSS_ALREADY_STOPPED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanStopResult.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### WlanifAntennaFreq [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanifAntennaFreq}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=442)*

<p>Antenna frequency.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanifAntennaFreq.ANTENNA_2_G">
            <td><code>ANTENNA_2_G</code></td>
            <td><code>1</code></td>
            <td><p>2.4 GHz.</p>

</td>
        </tr><tr id="WlanifAntennaFreq.ANTENNA_5_G">
            <td><code>ANTENNA_5_G</code></td>
            <td><code>2</code></td>
            <td><p>5 GHz.</p>

</td>
        </tr></table>

### WlanifFeature [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanifFeature}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=375)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanifFeature.DMA">
            <td><code>DMA</code></td>
            <td><code>1</code></td>
            <td><p>Supports DMA buffer transfer protocol</p>

</td>
        </tr><tr id="WlanifFeature.SYNTH">
            <td><code>SYNTH</code></td>
            <td><code>2</code></td>
            <td><p>Synthetic (i.e., non-physical) device</p>

</td>
        </tr></table>

### WlanifHistScope [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanifHistScope}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=458)*

<p>The scope of the histogram, e.g. if the histogram contains data for the entire station, or has
data for just a single antenna.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanifHistScope.STATION">
            <td><code>STATION</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="WlanifHistScope.PER_ANTENNA">
            <td><code>PER_ANTENNA</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### WlanifMlmeStatsType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#WlanifMlmeStatsType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=554)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WlanifMlmeStatsType.CLIENT">
            <td><code>CLIENT</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="WlanifMlmeStatsType.AP">
            <td><code>AP</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### StatsUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StatsUnion data-text="StatsUnion"}
*Defined in [fuchsia.hardware.wlanif/wlanif.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=581)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StatsUnion.client_mlme_stats">
            <td><code>client_mlme_stats</code></td>
            <td>
                <code><a class='link' href='#WlanifClientMlmeStats'>WlanifClientMlmeStats</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StatsUnion.ap_mlme_stats">
            <td><code>ap_mlme_stats</code></td>
            <td>
                <code><a class='link' href='#WlanifApMlmeStats'>WlanifApMlmeStats</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="WLANIF_MAX_HISTOGRAMS_PER_TYPE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=542">WLANIF_MAX_HISTOGRAMS_PER_TYPE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>For each histogram type (e.g. RSSI), there can be multiple histograms up to this limit. For
example, an interface might have 1 histogram for station-wide RSSI, but also 1 for each of the
antennas used by the interface.</p>

</td>
        </tr>
    <tr id="WLANIF_MAX_NOISE_FLOOR_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=433">WLANIF_MAX_NOISE_FLOOR_SAMPLES</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>All histograms have a fixed number of buckets. To save space, each histogram type
uses a vector to hold only non-empty buckets (a sparse histogram), with these constants as the
max size of each vector.
Noise floor values range from -255 to -1 dBm.</p>

</td>
        </tr>
    <tr id="WLANIF_MAX_RSSI_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=437">WLANIF_MAX_RSSI_SAMPLES</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>RSSI values range from -255 to -1 dBm.</p>

</td>
        </tr>
    <tr id="WLANIF_MAX_RX_RATE_INDEX_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=435">WLANIF_MAX_RX_RATE_INDEX_SAMPLES</a></td>
            <td>
                    <code>196</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Size of RX_RATE_INDEX lookup table (see comments in RxRateIndexHistogram).</p>

</td>
        </tr>
    <tr id="WLANIF_MAX_SNR_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=439">WLANIF_MAX_SNR_SAMPLES</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>SNR values range from 0 to 255 dB.</p>

</td>
        </tr>
    <tr id="WLANIF_NUM_RATES_AC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=552">WLANIF_NUM_RATES_AC</a></td>
            <td>
                    <code>120</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The number of 802.11AC rates in the WlanifRxRateIndexHistogram lookup table.</p>

</td>
        </tr>
    <tr id="WLANIF_NUM_RATES_B">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=546">WLANIF_NUM_RATES_B</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The number of 802.11B rates in the WlanifRxRateIndexHistogram lookup table.</p>

</td>
        </tr>
    <tr id="WLANIF_NUM_RATES_G">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=548">WLANIF_NUM_RATES_G</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The number of 802.11G rates in the WlanifRxRateIndexHistogram lookup table.</p>

</td>
        </tr>
    <tr id="WLANIF_NUM_RATES_N">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=550">WLANIF_NUM_RATES_N</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The number of 802.11N rates in the WlanifRxRateIndexHistogram lookup table.</p>

</td>
        </tr>
    <tr id="WLAN_IE_BODY_MAX_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=49">WLAN_IE_BODY_MAX_LEN</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>IEEE Std 802.11-2016, 9.4.2.25.1
IEEE mentions that an element body maximum length is 255 octets in the RSN element
section, but not in a dedicated section.</p>

</td>
        </tr>
    <tr id="WLAN_MAX_KEYLIST_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=143">WLAN_MAX_KEYLIST_SIZE</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_MAX_OP_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=52">WLAN_MAX_OP_RATES</a></td>
            <td>
                    <code>12</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_MSDU_MAX_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=44">WLAN_MSDU_MAX_LEN</a></td>
            <td>
                    <code>2304</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>IEEE Std 802.11-2016, Table 9-19</p>

</td>
        </tr>
    <tr id="WLAN_SCAN_MAX_SSIDS_PER_REQUEST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=19">WLAN_SCAN_MAX_SSIDS_PER_REQUEST</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_VIE_MAX_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=51">WLAN_VIE_MAX_LEN</a></td>
            <td>
                    <code>510</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="WLAN_WMM_PARAM_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.wlanif/wlanif.fidl;l=25">WLAN_WMM_PARAM_LEN</a></td>
            <td>
                    <code>18</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>WFA WMM v1.2, 2.2.2 Table 5
Length of the WMM Parameter Element body. This does not include IE and vendor IE headers,
and only includes the QoS Info, reserved, and AC parameters fields.</p>

</td>
        </tr>
    
</table>



