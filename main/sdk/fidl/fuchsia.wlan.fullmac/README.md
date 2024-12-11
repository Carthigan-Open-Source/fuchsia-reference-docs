<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.wlan.fullmac

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## WlanFullmacImpl {#WlanFullmacImpl}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=510)*
<p>Protocol definition for communication from the platform to the fullmac
vendor driver.</p>


### AssocResp {#WlanFullmacImpl.AssocResp}




#### Request {#WlanFullmacImpl.AssocResp_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplAssocRespRequest'>WlanFullmacImplAssocRespRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.AssocResp_Response}

&lt;EMPTY&gt;

### AuthResp {#WlanFullmacImpl.AuthResp}




#### Request {#WlanFullmacImpl.AuthResp_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplAuthRespRequest'>WlanFullmacImplAuthRespRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.AuthResp_Response}

&lt;EMPTY&gt;

### Connect {#WlanFullmacImpl.Connect}




#### Request {#WlanFullmacImpl.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplConnectRequest'>WlanFullmacImplConnectRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.Connect_Response}

&lt;EMPTY&gt;

### Deauth {#WlanFullmacImpl.Deauth}




#### Request {#WlanFullmacImpl.Deauth_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplDeauthRequest'>WlanFullmacImplDeauthRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.Deauth_Response}

&lt;EMPTY&gt;

### Disassoc {#WlanFullmacImpl.Disassoc}




#### Request {#WlanFullmacImpl.Disassoc_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplDisassocRequest'>WlanFullmacImplDisassocRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.Disassoc_Response}

&lt;EMPTY&gt;

### EapolTx {#WlanFullmacImpl.EapolTx}




#### Request {#WlanFullmacImpl.EapolTx_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplEapolTxRequest'>WlanFullmacImplEapolTxRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.EapolTx_Response}

&lt;EMPTY&gt;

### GetIfaceCounterStats {#WlanFullmacImpl.GetIfaceCounterStats}




#### Request {#WlanFullmacImpl.GetIfaceCounterStats_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.GetIfaceCounterStats_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_GetIfaceCounterStats_Result'>WlanFullmacImpl_GetIfaceCounterStats_Result</a></code>
            </td>
        </tr>
</table>

### GetIfaceHistogramStats {#WlanFullmacImpl.GetIfaceHistogramStats}




#### Request {#WlanFullmacImpl.GetIfaceHistogramStats_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.GetIfaceHistogramStats_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_GetIfaceHistogramStats_Result'>WlanFullmacImpl_GetIfaceHistogramStats_Result</a></code>
            </td>
        </tr>
</table>

### Init {#WlanFullmacImpl.Init}

<p>Initialize the FullMAC driver. This is the first request that the platform will make to the
FullMAC driver.</p>
<p>On initialization, MLME provides the client end to the WlanFullmacImplIfc protocol. The
driver must return the SME server end channel, which is used internally by the platform.
Typically, the SME server end channel is given to the FullMAC driver by
fuchsia.wlan.phyimpl/WlanPhyImpl.CreateIface.</p>
<p>If <code>Init</code> completes successfully, the platform will begin making other WlanFullmacImpl
requests to the FullMAC driver, and the FullMAC driver is free to make WlanFullmacImplIfc
requests to the platform. The platform may continue making WlanFullmacImpl requests until
the WlanFullmacImpl server unbinds.</p>
<p>Common errors include:</p>
<ul>
<li><code>ZX_ERR_ALREADY_BOUND</code>: <code>Init</code> was already called on this FullMAC driver.</li>
</ul>



#### Request {#WlanFullmacImpl.Init_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplInitRequest'>WlanFullmacImplInitRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.Init_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_Init_Result'>WlanFullmacImpl_Init_Result</a></code>
            </td>
        </tr>
</table>

### OnLinkStateChanged {#WlanFullmacImpl.OnLinkStateChanged}




#### Request {#WlanFullmacImpl.OnLinkStateChanged_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplOnLinkStateChangedRequest'>WlanFullmacImplOnLinkStateChangedRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.OnLinkStateChanged_Response}

&lt;EMPTY&gt;

### Query {#WlanFullmacImpl.Query}

<p>Returns high-level information describing the state of the FullMAC driver.
This is safe to call even before the call to WlanFullmacImpl::Start.</p>



#### Request {#WlanFullmacImpl.Query_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.Query_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_Query_Result'>WlanFullmacImpl_Query_Result</a></code>
            </td>
        </tr>
</table>

### QueryMacSublayerSupport {#WlanFullmacImpl.QueryMacSublayerSupport}




#### Request {#WlanFullmacImpl.QueryMacSublayerSupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.QueryMacSublayerSupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_QueryMacSublayerSupport_Result'>WlanFullmacImpl_QueryMacSublayerSupport_Result</a></code>
            </td>
        </tr>
</table>

### QuerySecuritySupport {#WlanFullmacImpl.QuerySecuritySupport}




#### Request {#WlanFullmacImpl.QuerySecuritySupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.QuerySecuritySupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_QuerySecuritySupport_Result'>WlanFullmacImpl_QuerySecuritySupport_Result</a></code>
            </td>
        </tr>
</table>

### QuerySpectrumManagementSupport {#WlanFullmacImpl.QuerySpectrumManagementSupport}




#### Request {#WlanFullmacImpl.QuerySpectrumManagementSupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.QuerySpectrumManagementSupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_QuerySpectrumManagementSupport_Result'>WlanFullmacImpl_QuerySpectrumManagementSupport_Result</a></code>
            </td>
        </tr>
</table>

### Reconnect {#WlanFullmacImpl.Reconnect}




#### Request {#WlanFullmacImpl.Reconnect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplReconnectRequest'>WlanFullmacImplReconnectRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.Reconnect_Response}

&lt;EMPTY&gt;

### Roam {#WlanFullmacImpl.Roam}

<p>Initiate a roam attempt, which moves association to a different BSS within the ESS.</p>



#### Request {#WlanFullmacImpl.Roam_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplRoamRequest'>WlanFullmacImplRoamRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.Roam_Response}

&lt;EMPTY&gt;

### SaeFrameTx {#WlanFullmacImpl.SaeFrameTx}

<p>Transmit an SAE authentication frame.</p>



#### Request {#WlanFullmacImpl.SaeFrameTx_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#SaeFrame'>SaeFrame</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.SaeFrameTx_Response}

&lt;EMPTY&gt;

### SaeHandshakeResp {#WlanFullmacImpl.SaeHandshakeResp}

<p>Informs the driver of the result of an SAE handshake.</p>



#### Request {#WlanFullmacImpl.SaeHandshakeResp_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplSaeHandshakeRespRequest'>WlanFullmacImplSaeHandshakeRespRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.SaeHandshakeResp_Response}

&lt;EMPTY&gt;

### SetKeys {#WlanFullmacImpl.SetKeys}

<p>Sets security keys for a connection. This is typically called after a successful key
exchange.</p>
<p>Note that the platform assumes that the driver will automatically delete keys on a
disconnect or key rotation.</p>



#### Request {#WlanFullmacImpl.SetKeys_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplSetKeysRequest'>WlanFullmacImplSetKeysRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.SetKeys_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacSetKeysResp'>WlanFullmacSetKeysResp</a></code>
            </td>
        </tr>
</table>

### StartBss {#WlanFullmacImpl.StartBss}




#### Request {#WlanFullmacImpl.StartBss_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplStartBssRequest'>WlanFullmacImplStartBssRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.StartBss_Response}

&lt;EMPTY&gt;

### StartScan {#WlanFullmacImpl.StartScan}




#### Request {#WlanFullmacImpl.StartScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplStartScanRequest'>WlanFullmacImplStartScanRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.StartScan_Response}

&lt;EMPTY&gt;

### StopBss {#WlanFullmacImpl.StopBss}




#### Request {#WlanFullmacImpl.StopBss_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplStopBssRequest'>WlanFullmacImplStopBssRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.StopBss_Response}

&lt;EMPTY&gt;

### WmmStatusReq {#WlanFullmacImpl.WmmStatusReq}




#### Request {#WlanFullmacImpl.WmmStatusReq_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.WmmStatusReq_Response}

&lt;EMPTY&gt;

## WlanFullmacImplIfc {#WlanFullmacImplIfc}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=312)*
<p>Protocol definition for communication from the fullmac vendor driver to the platform.</p>


### AssocInd {#WlanFullmacImplIfc.AssocInd}




#### Request {#WlanFullmacImplIfc.AssocInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcAssocIndRequest'>WlanFullmacImplIfcAssocIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.AssocInd_Response}

&lt;EMPTY&gt;

### AuthInd {#WlanFullmacImplIfc.AuthInd}




#### Request {#WlanFullmacImplIfc.AuthInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcAuthIndRequest'>WlanFullmacImplIfcAuthIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.AuthInd_Response}

&lt;EMPTY&gt;

### ConnectConf {#WlanFullmacImplIfc.ConnectConf}




#### Request {#WlanFullmacImplIfc.ConnectConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcConnectConfRequest'>WlanFullmacImplIfcConnectConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.ConnectConf_Response}

&lt;EMPTY&gt;

### DeauthConf {#WlanFullmacImplIfc.DeauthConf}




#### Request {#WlanFullmacImplIfc.DeauthConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcDeauthConfRequest'>WlanFullmacImplIfcDeauthConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.DeauthConf_Response}

&lt;EMPTY&gt;

### DeauthInd {#WlanFullmacImplIfc.DeauthInd}

<p>Report that the driver deauthenticated.</p>



#### Request {#WlanFullmacImplIfc.DeauthInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcDeauthIndRequest'>WlanFullmacImplIfcDeauthIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.DeauthInd_Response}

&lt;EMPTY&gt;

### DisassocConf {#WlanFullmacImplIfc.DisassocConf}

<p>Report the result of a previously-issued disassociate request. IEEE 802.11-2020 6.3.9.2.</p>



#### Request {#WlanFullmacImplIfc.DisassocConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcDisassocConfRequest'>WlanFullmacImplIfcDisassocConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.DisassocConf_Response}

&lt;EMPTY&gt;

### DisassocInd {#WlanFullmacImplIfc.DisassocInd}

<p>Report that disassociation with the specified peer occurred (IEEE 802.11-2020 6.3.9.3).</p>



#### Request {#WlanFullmacImplIfc.DisassocInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcDisassocIndRequest'>WlanFullmacImplIfcDisassocIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.DisassocInd_Response}

&lt;EMPTY&gt;

### EapolConf {#WlanFullmacImplIfc.EapolConf}

<p>Report the result of a EAPoL frame transmission (IEEE 802.11-2020 6.3.22.2).
EAPoL frames are transmitted by the platform via WlanFullmacImpl::EapolTx.</p>



#### Request {#WlanFullmacImplIfc.EapolConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcEapolConfRequest'>WlanFullmacImplIfcEapolConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.EapolConf_Response}

&lt;EMPTY&gt;

### EapolInd {#WlanFullmacImplIfc.EapolInd}

<p>Report that an EAPoL frame was received.</p>



#### Request {#WlanFullmacImplIfc.EapolInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcEapolIndRequest'>WlanFullmacImplIfcEapolIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.EapolInd_Response}

&lt;EMPTY&gt;

### OnChannelSwitch {#WlanFullmacImplIfc.OnChannelSwitch}




#### Request {#WlanFullmacImplIfc.OnChannelSwitch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacChannelSwitchInfo'>WlanFullmacChannelSwitchInfo</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.OnChannelSwitch_Response}

&lt;EMPTY&gt;

### OnPmkAvailable {#WlanFullmacImplIfc.OnPmkAvailable}

<p>Inform the platform that the PMK is available after a driver-handled SAE handshake.</p>



#### Request {#WlanFullmacImplIfc.OnPmkAvailable_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcOnPmkAvailableRequest'>WlanFullmacImplIfcOnPmkAvailableRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.OnPmkAvailable_Response}

&lt;EMPTY&gt;

### OnScanEnd {#WlanFullmacImplIfc.OnScanEnd}




#### Request {#WlanFullmacImplIfc.OnScanEnd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcOnScanEndRequest'>WlanFullmacImplIfcOnScanEndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.OnScanEnd_Response}

&lt;EMPTY&gt;

### OnScanResult {#WlanFullmacImplIfc.OnScanResult}




#### Request {#WlanFullmacImplIfc.OnScanResult_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcOnScanResultRequest'>WlanFullmacImplIfcOnScanResultRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.OnScanResult_Response}

&lt;EMPTY&gt;

### OnWmmStatusResp {#WlanFullmacImplIfc.OnWmmStatusResp}




#### Request {#WlanFullmacImplIfc.OnWmmStatusResp_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>wmm_params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanWmmParameters'>WlanWmmParameters</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.OnWmmStatusResp_Response}

&lt;EMPTY&gt;

### RoamConf {#WlanFullmacImplIfc.RoamConf}

<p>Report the result of an MLME-initiated roam attempt.</p>



#### Request {#WlanFullmacImplIfc.RoamConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcRoamConfRequest'>WlanFullmacImplIfcRoamConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.RoamConf_Response}

&lt;EMPTY&gt;

### RoamResultInd {#WlanFullmacImplIfc.RoamResultInd}

<p>Report the result of a fullmac-initiated roam attempt.</p>



#### Request {#WlanFullmacImplIfc.RoamResultInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcRoamResultIndRequest'>WlanFullmacImplIfcRoamResultIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.RoamResultInd_Response}

&lt;EMPTY&gt;

### RoamStartInd {#WlanFullmacImplIfc.RoamStartInd}

<p>Report that a fullmac-initiated roam attempt is in progress.
Fullmac must send this start indication for all roam attempts.</p>



#### Request {#WlanFullmacImplIfc.RoamStartInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcRoamStartIndRequest'>WlanFullmacImplIfcRoamStartIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.RoamStartInd_Response}

&lt;EMPTY&gt;

### SaeFrameRx {#WlanFullmacImplIfc.SaeFrameRx}

<p>Receive an SAE authentication frame.</p>



#### Request {#WlanFullmacImplIfc.SaeFrameRx_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#SaeFrame'>SaeFrame</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.SaeFrameRx_Response}

&lt;EMPTY&gt;

### SaeHandshakeInd {#WlanFullmacImplIfc.SaeHandshakeInd}




#### Request {#WlanFullmacImplIfc.SaeHandshakeInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcSaeHandshakeIndRequest'>WlanFullmacImplIfcSaeHandshakeIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.SaeHandshakeInd_Response}

&lt;EMPTY&gt;

### SignalReport {#WlanFullmacImplIfc.SignalReport}




#### Request {#WlanFullmacImplIfc.SignalReport_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacSignalReportIndication'>WlanFullmacSignalReportIndication</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.SignalReport_Response}

&lt;EMPTY&gt;

### StartConf {#WlanFullmacImplIfc.StartConf}

<p>Report the result of a WlanFullmacImpl::StartBss request.</p>



#### Request {#WlanFullmacImplIfc.StartConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcStartConfRequest'>WlanFullmacImplIfcStartConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.StartConf_Response}

&lt;EMPTY&gt;

### StopConf {#WlanFullmacImplIfc.StopConf}

<p>Report the result of a WlanFullmacImpl::StopBss request.</p>



#### Request {#WlanFullmacImplIfc.StopConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcStopConfRequest'>WlanFullmacImplIfcStopConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.StopConf_Response}

&lt;EMPTY&gt;

## WlanFullmacImplIfcBanjo {#WlanFullmacImplIfcBanjo}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=503)*


### AssocInd {#WlanFullmacImplIfcBanjo.AssocInd}




#### Request {#WlanFullmacImplIfcBanjo.AssocInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcAssocIndRequest'>WlanFullmacImplIfcAssocIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.AssocInd_Response}

&lt;EMPTY&gt;

### AuthInd {#WlanFullmacImplIfcBanjo.AuthInd}




#### Request {#WlanFullmacImplIfcBanjo.AuthInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcAuthIndRequest'>WlanFullmacImplIfcAuthIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.AuthInd_Response}

&lt;EMPTY&gt;

### ConnectConf {#WlanFullmacImplIfcBanjo.ConnectConf}




#### Request {#WlanFullmacImplIfcBanjo.ConnectConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcConnectConfRequest'>WlanFullmacImplIfcConnectConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.ConnectConf_Response}

&lt;EMPTY&gt;

### DeauthConf {#WlanFullmacImplIfcBanjo.DeauthConf}




#### Request {#WlanFullmacImplIfcBanjo.DeauthConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcDeauthConfRequest'>WlanFullmacImplIfcDeauthConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.DeauthConf_Response}

&lt;EMPTY&gt;

### DeauthInd {#WlanFullmacImplIfcBanjo.DeauthInd}

<p>Report that the driver deauthenticated.</p>



#### Request {#WlanFullmacImplIfcBanjo.DeauthInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcDeauthIndRequest'>WlanFullmacImplIfcDeauthIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.DeauthInd_Response}

&lt;EMPTY&gt;

### DisassocConf {#WlanFullmacImplIfcBanjo.DisassocConf}

<p>Report the result of a previously-issued disassociate request. IEEE 802.11-2020 6.3.9.2.</p>



#### Request {#WlanFullmacImplIfcBanjo.DisassocConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcDisassocConfRequest'>WlanFullmacImplIfcDisassocConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.DisassocConf_Response}

&lt;EMPTY&gt;

### DisassocInd {#WlanFullmacImplIfcBanjo.DisassocInd}

<p>Report that disassociation with the specified peer occurred (IEEE 802.11-2020 6.3.9.3).</p>



#### Request {#WlanFullmacImplIfcBanjo.DisassocInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcDisassocIndRequest'>WlanFullmacImplIfcDisassocIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.DisassocInd_Response}

&lt;EMPTY&gt;

### EapolConf {#WlanFullmacImplIfcBanjo.EapolConf}

<p>Report the result of a EAPoL frame transmission (IEEE 802.11-2020 6.3.22.2).
EAPoL frames are transmitted by the platform via WlanFullmacImpl::EapolTx.</p>



#### Request {#WlanFullmacImplIfcBanjo.EapolConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcEapolConfRequest'>WlanFullmacImplIfcEapolConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.EapolConf_Response}

&lt;EMPTY&gt;

### EapolInd {#WlanFullmacImplIfcBanjo.EapolInd}

<p>Report that an EAPoL frame was received.</p>



#### Request {#WlanFullmacImplIfcBanjo.EapolInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcEapolIndRequest'>WlanFullmacImplIfcEapolIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.EapolInd_Response}

&lt;EMPTY&gt;

### OnChannelSwitch {#WlanFullmacImplIfcBanjo.OnChannelSwitch}




#### Request {#WlanFullmacImplIfcBanjo.OnChannelSwitch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacChannelSwitchInfo'>WlanFullmacChannelSwitchInfo</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.OnChannelSwitch_Response}

&lt;EMPTY&gt;

### OnPmkAvailable {#WlanFullmacImplIfcBanjo.OnPmkAvailable}

<p>Inform the platform that the PMK is available after a driver-handled SAE handshake.</p>



#### Request {#WlanFullmacImplIfcBanjo.OnPmkAvailable_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcOnPmkAvailableRequest'>WlanFullmacImplIfcOnPmkAvailableRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.OnPmkAvailable_Response}

&lt;EMPTY&gt;

### OnScanEnd {#WlanFullmacImplIfcBanjo.OnScanEnd}




#### Request {#WlanFullmacImplIfcBanjo.OnScanEnd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcOnScanEndRequest'>WlanFullmacImplIfcOnScanEndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.OnScanEnd_Response}

&lt;EMPTY&gt;

### OnScanResult {#WlanFullmacImplIfcBanjo.OnScanResult}




#### Request {#WlanFullmacImplIfcBanjo.OnScanResult_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcOnScanResultRequest'>WlanFullmacImplIfcOnScanResultRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.OnScanResult_Response}

&lt;EMPTY&gt;

### OnWmmStatusResp {#WlanFullmacImplIfcBanjo.OnWmmStatusResp}




#### Request {#WlanFullmacImplIfcBanjo.OnWmmStatusResp_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>wmm_params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanWmmParameters'>WlanWmmParameters</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.OnWmmStatusResp_Response}

&lt;EMPTY&gt;

### RoamConf {#WlanFullmacImplIfcBanjo.RoamConf}

<p>Report the result of an MLME-initiated roam attempt.</p>



#### Request {#WlanFullmacImplIfcBanjo.RoamConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcRoamConfRequest'>WlanFullmacImplIfcRoamConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.RoamConf_Response}

&lt;EMPTY&gt;

### RoamResultInd {#WlanFullmacImplIfcBanjo.RoamResultInd}

<p>Report the result of a fullmac-initiated roam attempt.</p>



#### Request {#WlanFullmacImplIfcBanjo.RoamResultInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcRoamResultIndRequest'>WlanFullmacImplIfcRoamResultIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.RoamResultInd_Response}

&lt;EMPTY&gt;

### RoamStartInd {#WlanFullmacImplIfcBanjo.RoamStartInd}

<p>Report that a fullmac-initiated roam attempt is in progress.
Fullmac must send this start indication for all roam attempts.</p>



#### Request {#WlanFullmacImplIfcBanjo.RoamStartInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcRoamStartIndRequest'>WlanFullmacImplIfcRoamStartIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.RoamStartInd_Response}

&lt;EMPTY&gt;

### SaeFrameRx {#WlanFullmacImplIfcBanjo.SaeFrameRx}

<p>Receive an SAE authentication frame.</p>



#### Request {#WlanFullmacImplIfcBanjo.SaeFrameRx_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>frame</code></td>
            <td>
                <code><a class='link' href='#SaeFrame'>SaeFrame</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.SaeFrameRx_Response}

&lt;EMPTY&gt;

### SaeHandshakeInd {#WlanFullmacImplIfcBanjo.SaeHandshakeInd}




#### Request {#WlanFullmacImplIfcBanjo.SaeHandshakeInd_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcSaeHandshakeIndRequest'>WlanFullmacImplIfcSaeHandshakeIndRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.SaeHandshakeInd_Response}

&lt;EMPTY&gt;

### SignalReport {#WlanFullmacImplIfcBanjo.SignalReport}




#### Request {#WlanFullmacImplIfcBanjo.SignalReport_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ind</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacSignalReportIndication'>WlanFullmacSignalReportIndication</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.SignalReport_Response}

&lt;EMPTY&gt;

### StartConf {#WlanFullmacImplIfcBanjo.StartConf}

<p>Report the result of a WlanFullmacImpl::StartBss request.</p>



#### Request {#WlanFullmacImplIfcBanjo.StartConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcStartConfRequest'>WlanFullmacImplIfcStartConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.StartConf_Response}

&lt;EMPTY&gt;

### StopConf {#WlanFullmacImplIfcBanjo.StopConf}

<p>Report the result of a WlanFullmacImpl::StopBss request.</p>



#### Request {#WlanFullmacImplIfcBanjo.StopConf_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcStopConfRequest'>WlanFullmacImplIfcStopConfRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfcBanjo.StopConf_Response}

&lt;EMPTY&gt;


## **STRUCTS**

### WlanFullmacAntennaId  {#WlanFullmacAntennaId data-text="WlanFullmacAntennaId"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=178)*
<p>Identifier for antenna.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacAntennaId.freq">
            <td><code>freq</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacAntennaFreq'>WlanFullmacAntennaFreq</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacAntennaId.index">
            <td><code>index</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>0 indexed antenna number of freq.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacBandCapability  {#WlanFullmacBandCapability data-text="WlanFullmacBandCapability"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=108)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacBandCapability.band">
            <td><code>band</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#WlanBand'>WlanBand</a></code>
            </td>
            <td><p>The values of this struct apply to the band indicated in this field.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacBandCapability.basic_rates">
            <td><code>basic_rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;:12</code>
            </td>
            <td><p>Basic rates supported in units of 500 kbit/s (as defined in
IEEE Std 802.11-2016, 9.4.2.3), e.g., 0x02 represents 1 Mbps.
The value returned by this type indicates all the non-HT rates
the device supports transmitting and receiving.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacBandCapability.ht_supported">
            <td><code>ht_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If the device supports the HT PHY mode in this band, then ht_supported is
set to true, and the value in ht_caps indicates the capabilities. Otherwise,
ht_supported is set to false.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacBandCapability.ht_caps">
            <td><code>ht_caps</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#HtCapabilities'>HtCapabilities</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacBandCapability.vht_supported">
            <td><code>vht_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If the device supports the VHT PHY mode in this band, then vht_supported is
set to true, and the value in vht_caps indicates the capabilities. Otherwise,
vht_supported is set to false.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacBandCapability.vht_caps">
            <td><code>vht_caps</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#VhtCapabilities'>VhtCapabilities</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacBandCapability.operating_channel_count">
            <td><code>operating_channel_count</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>A list of operating channels considered valid by hardware, in the context of
regulatory information known to the device driver, at the time of its
construction during iface creation. In this context, an operating channel
means a channel which APs may transmit Beacon frames on in the current
regulatory domain.</p>
<p>This list should be used to determine efficacy of subsequent requests to
scan a subset of channels using the iface, or to determine which operating
channel to use when starting an AP.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacBandCapability.operating_channel_list">
            <td><code>operating_channel_list</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;256&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacChannelSwitchInfo  {#WlanFullmacChannelSwitchInfo data-text="WlanFullmacChannelSwitchInfo"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=306)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacChannelSwitchInfo.new_channel">
            <td><code>new_channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacHistBucket  {#WlanFullmacHistBucket data-text="WlanFullmacHistBucket"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=149)*
<p>Histogram bucket.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacHistBucket.bucket_index">
            <td><code>bucket_index</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Index into a lookup table for each histogram type. The lookup table for each type is
described below in the comments for each type.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacHistBucket.num_samples">
            <td><code>num_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The count of samples in the bucket.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacIfaceCounterStats  {#WlanFullmacIfaceCounterStats data-text="WlanFullmacIfaceCounterStats"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=284)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacIfaceCounterStats.rx_unicast_total">
            <td><code>rx_unicast_total</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacIfaceCounterStats.rx_unicast_drop">
            <td><code>rx_unicast_drop</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacIfaceCounterStats.rx_multicast">
            <td><code>rx_multicast</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacIfaceCounterStats.tx_total">
            <td><code>tx_total</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacIfaceCounterStats.tx_drop">
            <td><code>tx_drop</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacImpl_GetIfaceCounterStats_Response  {#WlanFullmacImpl_GetIfaceCounterStats_Response data-text="WlanFullmacImpl_GetIfaceCounterStats_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=662)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacImpl_GetIfaceCounterStats_Response.stats">
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacIfaceCounterStats'>WlanFullmacIfaceCounterStats</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacImpl_GetIfaceHistogramStats_Response  {#WlanFullmacImpl_GetIfaceHistogramStats_Response data-text="WlanFullmacImpl_GetIfaceHistogramStats_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=665)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacImpl_GetIfaceHistogramStats_Response.stats">
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacIfaceHistogramStats'>WlanFullmacIfaceHistogramStats</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacImpl_QueryMacSublayerSupport_Response  {#WlanFullmacImpl_QueryMacSublayerSupport_Response data-text="WlanFullmacImpl_QueryMacSublayerSupport_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=550)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacImpl_QueryMacSublayerSupport_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#MacSublayerSupport'>MacSublayerSupport</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacImpl_QuerySecuritySupport_Response  {#WlanFullmacImpl_QuerySecuritySupport_Response data-text="WlanFullmacImpl_QuerySecuritySupport_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=553)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacImpl_QuerySecuritySupport_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#SecuritySupport'>SecuritySupport</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacImpl_QuerySpectrumManagementSupport_Response  {#WlanFullmacImpl_QuerySpectrumManagementSupport_Response data-text="WlanFullmacImpl_QuerySpectrumManagementSupport_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=556)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacImpl_QuerySpectrumManagementSupport_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#SpectrumManagementSupport'>SpectrumManagementSupport</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacNoiseFloorHistogram  {#WlanFullmacNoiseFloorHistogram data-text="WlanFullmacNoiseFloorHistogram"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=192)*
<p>Histogram for noise floor samples.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacNoiseFloorHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacHistScope'>WlanFullmacHistScope</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacNoiseFloorHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacAntennaId'>WlanFullmacAntennaId</a></code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacNoiseFloorHistogram.noise_floor_samples">
            <td><code>noise_floor_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanFullmacHistBucket'>WlanFullmacHistBucket</a>&gt;:255</code>
            </td>
            <td><p>Sparse histogram of noise floor of current channel in dBm. Each sample's bucket_index is an
index into this list of dBm values: [-255, -254, ... -1]. For example, if
noise_floor_samples contains a WlanFullmacHistBucket with bucket_index = 165 and num_samples =
50, that means there were 50 frames counted that had a noise floor of -90 dBm.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacNoiseFloorHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacRssiHistogram  {#WlanFullmacRssiHistogram data-text="WlanFullmacRssiHistogram"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=240)*
<p>Histogram for received signal strength indicator (RSSI).</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacRssiHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacHistScope'>WlanFullmacHistScope</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacRssiHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacAntennaId'>WlanFullmacAntennaId</a></code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacRssiHistogram.rssi_samples">
            <td><code>rssi_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanFullmacHistBucket'>WlanFullmacHistBucket</a>&gt;:255</code>
            </td>
            <td><p>Sparse histogram of RSSI of AP in dBm. Each sample's bucket_index is an index
into this list of dBm values: [-255, -254, ... -1]. For example, if rssi_samples
contains a WlanFullmacHistBucket with bucket_index = 225 and num_samples = 50, that means
there were 50 frames counted that had a signal level of -30 dBm.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacRssiHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacRssiStats  {#WlanFullmacRssiStats data-text="WlanFullmacRssiStats"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=143)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacRssiStats.hist">
            <td><code>hist</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacRxRateIndexHistogram  {#WlanFullmacRxRateIndexHistogram data-text="WlanFullmacRxRateIndexHistogram"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=206)*
<p>Histogram for received data rate.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacRxRateIndexHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacHistScope'>WlanFullmacHistScope</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacRxRateIndexHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacAntennaId'>WlanFullmacAntennaId</a></code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacRxRateIndexHistogram.rx_rate_index_samples">
            <td><code>rx_rate_index_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanFullmacHistBucket'>WlanFullmacHistBucket</a>&gt;:196</code>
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
<p>For example, if rx_rate_index_samples contains a WlanFullmacHistBucket with bucket_index = 75
and num_samples = 50, that means there were 50 frames counted that had a rate corresponding
to N-MCS 15 (BW40:SGI).</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacRxRateIndexHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacSetKeysResp  {#WlanFullmacSetKeysResp data-text="WlanFullmacSetKeysResp"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=29)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacSetKeysResp.statuslist">
            <td><code>statuslist</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a>&gt;:4</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacSignalReportIndication  {#WlanFullmacSignalReportIndication data-text="WlanFullmacSignalReportIndication"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=103)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacSignalReportIndication.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacSignalReportIndication.snr_db">
            <td><code>snr_db</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacSnrHistogram  {#WlanFullmacSnrHistogram data-text="WlanFullmacSnrHistogram"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=254)*
<p>Histogram for signal to noise ratio (SNR).</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacSnrHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacHistScope'>WlanFullmacHistScope</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacSnrHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacAntennaId'>WlanFullmacAntennaId</a></code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacSnrHistogram.snr_samples">
            <td><code>snr_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanFullmacHistBucket'>WlanFullmacHistBucket</a>&gt;:256</code>
            </td>
            <td><p>Sparse histogram of signal to noise ratio in dB. Each sample's bucket_index is an index
into this list of dB values: [0, 1, ... 255]. For example, if snr_samples contains a
WlanFullmacHistBucket with value = 60 and num_samples = 50, that means there were 50 frames
counted that had a SNR of 60 dB.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacSnrHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>
</td>
            <td>0</td>
        </tr>
</table>


## **ENUMS**

### EapolTxResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EapolTxResult data-text="EapolTxResult"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=98)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EapolTxResult.SUCCESS">
<td><h3 id="EapolTxResult.SUCCESS" class="add-link hide-from-toc">SUCCESS</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="EapolTxResult.TRANSMISSION_FAILURE">
<td><h3 id="EapolTxResult.TRANSMISSION_FAILURE" class="add-link hide-from-toc">TRANSMISSION_FAILURE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### StartResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StartResult data-text="StartResult"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=85)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StartResult.SUCCESS">
<td><h3 id="StartResult.SUCCESS" class="add-link hide-from-toc">SUCCESS</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="StartResult.BSS_ALREADY_STARTED_OR_JOINED">
<td><h3 id="StartResult.BSS_ALREADY_STARTED_OR_JOINED" class="add-link hide-from-toc">BSS_ALREADY_STARTED_OR_JOINED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="StartResult.RESET_REQUIRED_BEFORE_START">
<td><h3 id="StartResult.RESET_REQUIRED_BEFORE_START" class="add-link hide-from-toc">RESET_REQUIRED_BEFORE_START</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="StartResult.NOT_SUPPORTED">
<td><h3 id="StartResult.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### StopResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StopResult data-text="StopResult"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=92)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StopResult.SUCCESS">
<td><h3 id="StopResult.SUCCESS" class="add-link hide-from-toc">SUCCESS</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="StopResult.BSS_ALREADY_STOPPED">
<td><h3 id="StopResult.BSS_ALREADY_STOPPED" class="add-link hide-from-toc">BSS_ALREADY_STOPPED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="StopResult.INTERNAL_ERROR">
<td><h3 id="StopResult.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### WlanAssocResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanAssocResult data-text="WlanAssocResult"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=72)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanAssocResult.SUCCESS">
<td><h3 id="WlanAssocResult.SUCCESS" class="add-link hide-from-toc">SUCCESS</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="WlanAssocResult.REFUSED_REASON_UNSPECIFIED">
<td><h3 id="WlanAssocResult.REFUSED_REASON_UNSPECIFIED" class="add-link hide-from-toc">REFUSED_REASON_UNSPECIFIED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WlanAssocResult.REFUSED_NOT_AUTHENTICATED">
<td><h3 id="WlanAssocResult.REFUSED_NOT_AUTHENTICATED" class="add-link hide-from-toc">REFUSED_NOT_AUTHENTICATED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="WlanAssocResult.REFUSED_CAPABILITIES_MISMATCH">
<td><h3 id="WlanAssocResult.REFUSED_CAPABILITIES_MISMATCH" class="add-link hide-from-toc">REFUSED_CAPABILITIES_MISMATCH</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="WlanAssocResult.REFUSED_EXTERNAL_REASON">
<td><h3 id="WlanAssocResult.REFUSED_EXTERNAL_REASON" class="add-link hide-from-toc">REFUSED_EXTERNAL_REASON</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="WlanAssocResult.REFUSED_AP_OUT_OF_MEMORY">
<td><h3 id="WlanAssocResult.REFUSED_AP_OUT_OF_MEMORY" class="add-link hide-from-toc">REFUSED_AP_OUT_OF_MEMORY</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="WlanAssocResult.REFUSED_BASIC_RATES_MISMATCH">
<td><h3 id="WlanAssocResult.REFUSED_BASIC_RATES_MISMATCH" class="add-link hide-from-toc">REFUSED_BASIC_RATES_MISMATCH</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="WlanAssocResult.REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED">
<td><h3 id="WlanAssocResult.REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED" class="add-link hide-from-toc">REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="WlanAssocResult.REFUSED_TEMPORARILY">
<td><h3 id="WlanAssocResult.REFUSED_TEMPORARILY" class="add-link hide-from-toc">REFUSED_TEMPORARILY</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
</table>

### WlanAuthResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanAuthResult data-text="WlanAuthResult"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=63)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanAuthResult.SUCCESS">
<td><h3 id="WlanAuthResult.SUCCESS" class="add-link hide-from-toc">SUCCESS</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="WlanAuthResult.REFUSED">
<td><h3 id="WlanAuthResult.REFUSED" class="add-link hide-from-toc">REFUSED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WlanAuthResult.ANTI_CLOGGING_TOKEN_REQUIRED">
<td><h3 id="WlanAuthResult.ANTI_CLOGGING_TOKEN_REQUIRED" class="add-link hide-from-toc">ANTI_CLOGGING_TOKEN_REQUIRED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="WlanAuthResult.FINITE_CYCLIC_GROUP_NOT_SUPPORTED">
<td><h3 id="WlanAuthResult.FINITE_CYCLIC_GROUP_NOT_SUPPORTED" class="add-link hide-from-toc">FINITE_CYCLIC_GROUP_NOT_SUPPORTED</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="WlanAuthResult.REJECTED">
<td><h3 id="WlanAuthResult.REJECTED" class="add-link hide-from-toc">REJECTED</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="WlanAuthResult.FAILURE_TIMEOUT">
<td><h3 id="WlanAuthResult.FAILURE_TIMEOUT" class="add-link hide-from-toc">FAILURE_TIMEOUT</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
</table>

### WlanAuthType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanAuthType data-text="WlanAuthType"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=20)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanAuthType.OPEN_SYSTEM">
<td><h3 id="WlanAuthType.OPEN_SYSTEM" class="add-link hide-from-toc">OPEN_SYSTEM</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WlanAuthType.SHARED_KEY">
<td><h3 id="WlanAuthType.SHARED_KEY" class="add-link hide-from-toc">SHARED_KEY</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="WlanAuthType.FAST_BSS_TRANSITION">
<td><h3 id="WlanAuthType.FAST_BSS_TRANSITION" class="add-link hide-from-toc">FAST_BSS_TRANSITION</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="WlanAuthType.SAE">
<td><h3 id="WlanAuthType.SAE" class="add-link hide-from-toc">SAE</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### WlanFullmacAntennaFreq [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanFullmacAntennaFreq data-text="WlanFullmacAntennaFreq"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=170)*
<p>Antenna frequency.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanFullmacAntennaFreq.ANTENNA_2_G">
<td><h3 id="WlanFullmacAntennaFreq.ANTENNA_2_G" class="add-link hide-from-toc">ANTENNA_2_G</h3></td>
            <td><code>1</code></td>
            <td><p>2.4 GHz.</p>
</td>
        </tr>
        <tr id="WlanFullmacAntennaFreq.ANTENNA_5_G">
<td><h3 id="WlanFullmacAntennaFreq.ANTENNA_5_G" class="add-link hide-from-toc">ANTENNA_5_G</h3></td>
            <td><code>2</code></td>
            <td><p>5 GHz.</p>
</td>
        </tr>
</table>

### WlanFullmacHistScope [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanFullmacHistScope data-text="WlanFullmacHistScope"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=186)*
<p>The scope of the histogram, e.g. if the histogram contains data for the entire station, or has
data for just a single antenna.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanFullmacHistScope.STATION">
<td><h3 id="WlanFullmacHistScope.STATION" class="add-link hide-from-toc">STATION</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WlanFullmacHistScope.PER_ANTENNA">
<td><h3 id="WlanFullmacHistScope.PER_ANTENNA" class="add-link hide-from-toc">PER_ANTENNA</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### WlanScanResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanScanResult data-text="WlanScanResult"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=54)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanScanResult.SUCCESS">
<td><h3 id="WlanScanResult.SUCCESS" class="add-link hide-from-toc">SUCCESS</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="WlanScanResult.NOT_SUPPORTED">
<td><h3 id="WlanScanResult.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WlanScanResult.INVALID_ARGS">
<td><h3 id="WlanScanResult.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="WlanScanResult.INTERNAL_ERROR">
<td><h3 id="WlanScanResult.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="WlanScanResult.SHOULD_WAIT">
<td><h3 id="WlanScanResult.SHOULD_WAIT" class="add-link hide-from-toc">SHOULD_WAIT</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="WlanScanResult.CANCELED_BY_DRIVER_OR_FIRMWARE">
<td><h3 id="WlanScanResult.CANCELED_BY_DRIVER_OR_FIRMWARE" class="add-link hide-from-toc">CANCELED_BY_DRIVER_OR_FIRMWARE</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
</table>

### WlanScanType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanScanType data-text="WlanScanType"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=11)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanScanType.ACTIVE">
<td><h3 id="WlanScanType.ACTIVE" class="add-link hide-from-toc">ACTIVE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WlanScanType.PASSIVE">
<td><h3 id="WlanScanType.PASSIVE" class="add-link hide-from-toc">PASSIVE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### DeleteKeyDescriptor  {#DeleteKeyDescriptor data-text="DeleteKeyDescriptor"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=33)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeleteKeyDescriptor.key_id">
<td><h3 id="DeleteKeyDescriptor.key_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>key_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
        <tr id="DeleteKeyDescriptor.key_type">
<td><h3 id="DeleteKeyDescriptor.key_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>key_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanKeyType'>WlanKeyType</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DeleteKeyDescriptor.address">
<td><h3 id="DeleteKeyDescriptor.address" class="add-link hide-from-toc">3</h3></td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SaeFrame  {#SaeFrame data-text="SaeFrame"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=41)*
<p>Contains the information of SAE authentication frames. Shared between transmit and receive
directions, see WlanFullmacImplIfc::SaeFrameRx and WlanFullmacImpl::SaeFrameTx.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SaeFrame.peer_sta_address">
<td><h3 id="SaeFrame.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The peer's MAC address. Required.</p>
</td>
        </tr>
        <tr id="SaeFrame.status_code">
<td><h3 id="SaeFrame.status_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>status_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#StatusCode'>StatusCode</a></code>
            </td>
            <td><p>The status code for this SAE frame. Required.</p>
</td>
        </tr>
        <tr id="SaeFrame.seq_num">
<td><h3 id="SaeFrame.seq_num" class="add-link hide-from-toc">3</h3></td>
            <td><code>seq_num</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The sequence number. Required.</p>
</td>
        </tr>
        <tr id="SaeFrame.sae_fields">
<td><h3 id="SaeFrame.sae_fields" class="add-link hide-from-toc">4</h3></td>
            <td><code>sae_fields</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Contains fields in the frame body relevant to SAE.
See IEEE Std 802.11-2016 table 9-35 and table 9-36 for more details.
Required.</p>
</td>
        </tr>
</table>

### WlanFullmacIfaceHistogramStats  {#WlanFullmacIfaceHistogramStats data-text="WlanFullmacIfaceHistogramStats"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=293)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacIfaceHistogramStats.noise_floor_histograms">
<td><h3 id="WlanFullmacIfaceHistogramStats.noise_floor_histograms" class="add-link hide-from-toc">1</h3></td>
            <td><code>noise_floor_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanFullmacNoiseFloorHistogram'>WlanFullmacNoiseFloorHistogram</a>&gt;:8</code>
            </td>
            <td><p>Noise floor histogram(s).</p>
</td>
        </tr>
        <tr id="WlanFullmacIfaceHistogramStats.rssi_histograms">
<td><h3 id="WlanFullmacIfaceHistogramStats.rssi_histograms" class="add-link hide-from-toc">2</h3></td>
            <td><code>rssi_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanFullmacRssiHistogram'>WlanFullmacRssiHistogram</a>&gt;:8</code>
            </td>
            <td><p>Received signal strength indicator (RSSI) histogram(s).</p>
</td>
        </tr>
        <tr id="WlanFullmacIfaceHistogramStats.rx_rate_index_histograms">
<td><h3 id="WlanFullmacIfaceHistogramStats.rx_rate_index_histograms" class="add-link hide-from-toc">3</h3></td>
            <td><code>rx_rate_index_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanFullmacRxRateIndexHistogram'>WlanFullmacRxRateIndexHistogram</a>&gt;:8</code>
            </td>
            <td><p>Received rate index histogram(s).</p>
</td>
        </tr>
        <tr id="WlanFullmacIfaceHistogramStats.snr_histograms">
<td><h3 id="WlanFullmacIfaceHistogramStats.snr_histograms" class="add-link hide-from-toc">4</h3></td>
            <td><code>snr_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanFullmacSnrHistogram'>WlanFullmacSnrHistogram</a>&gt;:8</code>
            </td>
            <td><p>Signal to noise ratio (SNR) histogram(s).</p>
</td>
        </tr>
</table>

### WlanFullmacImplAssocRespRequest  {#WlanFullmacImplAssocRespRequest data-text="WlanFullmacImplAssocRespRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=624)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplAssocRespRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplAssocRespRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplAssocRespRequest.result_code">
<td><h3 id="WlanFullmacImplAssocRespRequest.result_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#WlanAssocResult'>WlanAssocResult</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplAssocRespRequest.association_id">
<td><h3 id="WlanFullmacImplAssocRespRequest.association_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>association_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplAuthRespRequest  {#WlanFullmacImplAuthRespRequest data-text="WlanFullmacImplAuthRespRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=616)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplAuthRespRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplAuthRespRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplAuthRespRequest.result_code">
<td><h3 id="WlanFullmacImplAuthRespRequest.result_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#WlanAuthResult'>WlanAuthResult</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplConnectRequest  {#WlanFullmacImplConnectRequest data-text="WlanFullmacImplConnectRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=587)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplConnectRequest.selected_bss">
<td><h3 id="WlanFullmacImplConnectRequest.selected_bss" class="add-link hide-from-toc">1</h3></td>
            <td><code>selected_bss</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#BssDescription'>BssDescription</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplConnectRequest.connect_failure_timeout">
<td><h3 id="WlanFullmacImplConnectRequest.connect_failure_timeout" class="add-link hide-from-toc">2</h3></td>
            <td><code>connect_failure_timeout</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Timeout specified in beacon interval.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplConnectRequest.auth_type">
<td><h3 id="WlanFullmacImplConnectRequest.auth_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>auth_type</code></td>
            <td>
                <code><a class='link' href='#WlanAuthType'>WlanAuthType</a></code>
            </td>
            <td><p>Additional parameters specific to the authentication exchange.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplConnectRequest.sae_password">
<td><h3 id="WlanFullmacImplConnectRequest.sae_password" class="add-link hide-from-toc">4</h3></td>
            <td><code>sae_password</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>sae_password is ignored except when SAE_DRIVER_AUTH is enabled and the
auth_type is SAE.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplConnectRequest.wep_key">
<td><h3 id="WlanFullmacImplConnectRequest.wep_key" class="add-link hide-from-toc">5</h3></td>
            <td><code>wep_key</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanKeyConfig'>WlanKeyConfig</a></code>
            </td>
            <td><p>WEP key used in the authentication exchange. Only included for WEP security type.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplConnectRequest.security_ie">
<td><h3 id="WlanFullmacImplConnectRequest.security_ie" class="add-link hide-from-toc">6</h3></td>
            <td><code>security_ie</code></td>
            <td>
                <code>vector&lt;uint8&gt;:257</code>
            </td>
            <td><p>Additional parameters specific to the association exchange.</p>
</td>
        </tr>
</table>

### WlanFullmacImplDeauthRequest  {#WlanFullmacImplDeauthRequest data-text="WlanFullmacImplDeauthRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=620)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplDeauthRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplDeauthRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplDeauthRequest.reason_code">
<td><h3 id="WlanFullmacImplDeauthRequest.reason_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ReasonCode'>ReasonCode</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplDisassocRequest  {#WlanFullmacImplDisassocRequest data-text="WlanFullmacImplDisassocRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=629)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplDisassocRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplDisassocRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplDisassocRequest.reason_code">
<td><h3 id="WlanFullmacImplDisassocRequest.reason_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ReasonCode'>ReasonCode</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplEapolTxRequest  {#WlanFullmacImplEapolTxRequest data-text="WlanFullmacImplEapolTxRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=655)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplEapolTxRequest.src_addr">
<td><h3 id="WlanFullmacImplEapolTxRequest.src_addr" class="add-link hide-from-toc">1</h3></td>
            <td><code>src_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplEapolTxRequest.dst_addr">
<td><h3 id="WlanFullmacImplEapolTxRequest.dst_addr" class="add-link hide-from-toc">2</h3></td>
            <td><code>dst_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplEapolTxRequest.data">
<td><h3 id="WlanFullmacImplEapolTxRequest.data" class="add-link hide-from-toc">3</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplIfcAssocIndRequest  {#WlanFullmacImplIfcAssocIndRequest data-text="WlanFullmacImplIfcAssocIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=410)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcAssocIndRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplIfcAssocIndRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcAssocIndRequest.listen_interval">
<td><h3 id="WlanFullmacImplIfcAssocIndRequest.listen_interval" class="add-link hide-from-toc">2</h3></td>
            <td><code>listen_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcAssocIndRequest.ssid">
<td><h3 id="WlanFullmacImplIfcAssocIndRequest.ssid" class="add-link hide-from-toc">3</h3></td>
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcAssocIndRequest.rsne">
<td><h3 id="WlanFullmacImplIfcAssocIndRequest.rsne" class="add-link hide-from-toc">4</h3></td>
            <td><code>rsne</code></td>
            <td>
                <code>vector&lt;uint8&gt;:257</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcAssocIndRequest.vendor_ie">
<td><h3 id="WlanFullmacImplIfcAssocIndRequest.vendor_ie" class="add-link hide-from-toc">5</h3></td>
            <td><code>vendor_ie</code></td>
            <td>
                <code>vector&lt;uint8&gt;:514</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplIfcAuthIndRequest  {#WlanFullmacImplIfcAuthIndRequest data-text="WlanFullmacImplIfcAuthIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=393)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcAuthIndRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplIfcAuthIndRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcAuthIndRequest.auth_type">
<td><h3 id="WlanFullmacImplIfcAuthIndRequest.auth_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>auth_type</code></td>
            <td>
                <code><a class='link' href='#WlanAuthType'>WlanAuthType</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplIfcConnectConfRequest  {#WlanFullmacImplIfcConnectConfRequest data-text="WlanFullmacImplIfcConnectConfRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=325)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcConnectConfRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplIfcConnectConfRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcConnectConfRequest.result_code">
<td><h3 id="WlanFullmacImplIfcConnectConfRequest.result_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#StatusCode'>StatusCode</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcConnectConfRequest.association_id">
<td><h3 id="WlanFullmacImplIfcConnectConfRequest.association_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>association_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcConnectConfRequest.association_ies">
<td><h3 id="WlanFullmacImplIfcConnectConfRequest.association_ies" class="add-link hide-from-toc">4</h3></td>
            <td><code>association_ies</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplIfcDeauthConfRequest  {#WlanFullmacImplIfcDeauthConfRequest data-text="WlanFullmacImplIfcDeauthConfRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=397)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcDeauthConfRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplIfcDeauthConfRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplIfcDeauthIndRequest  {#WlanFullmacImplIfcDeauthIndRequest data-text="WlanFullmacImplIfcDeauthIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=401)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcDeauthIndRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplIfcDeauthIndRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>MAC address of the peer. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcDeauthIndRequest.reason_code">
<td><h3 id="WlanFullmacImplIfcDeauthIndRequest.reason_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ReasonCode'>ReasonCode</a></code>
            </td>
            <td><p>Reason code for deauthentication. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcDeauthIndRequest.locally_initiated">
<td><h3 id="WlanFullmacImplIfcDeauthIndRequest.locally_initiated" class="add-link hide-from-toc">3</h3></td>
            <td><code>locally_initiated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>locally_initiated is true if deauth is initiated from the device,
and is false if it's initiated remotely (e.g. due to deauth frame)</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcDisassocConfRequest  {#WlanFullmacImplIfcDisassocConfRequest data-text="WlanFullmacImplIfcDisassocConfRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=419)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcDisassocConfRequest.status">
<td><h3 id="WlanFullmacImplIfcDisassocConfRequest.status" class="add-link hide-from-toc">1</h3></td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td><p>ZX_OK indicates that the disassociate request was serviced and the peer was
disassociated. Other errors indicate that the request could not be serviced, for these
or other reasons:</p>
<ul>
<li>ZX_ERR_BAD_STATE: association not possible in current state (e.g. disconnected)</li>
<li>ZX_ERR_INVALID_ARGS: no association exists with specified peer</li>
<li>ZX_ERR_SHOULD_WAIT: disassociate request could not be serviced because firmware or
driver was busy</li>
</ul>
</td>
        </tr>
</table>

### WlanFullmacImplIfcDisassocIndRequest  {#WlanFullmacImplIfcDisassocIndRequest data-text="WlanFullmacImplIfcDisassocIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=430)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcDisassocIndRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplIfcDisassocIndRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>Address of the peer that was disassociated. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcDisassocIndRequest.reason_code">
<td><h3 id="WlanFullmacImplIfcDisassocIndRequest.reason_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ReasonCode'>ReasonCode</a></code>
            </td>
            <td><p>Reason for the disassociation. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcDisassocIndRequest.locally_initiated">
<td><h3 id="WlanFullmacImplIfcDisassocIndRequest.locally_initiated" class="add-link hide-from-toc">3</h3></td>
            <td><code>locally_initiated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the disassociation was initiated from the device. Required.
locally_initiated is true if disassociation was initiated from the device (e.g. firmware
or vendor driver started the disassociation); false if the disassociation was initiated
externally (e.g. due to receipt of a disassociate frame from an AP).</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcEapolConfRequest  {#WlanFullmacImplIfcEapolConfRequest data-text="WlanFullmacImplIfcEapolConfRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=453)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcEapolConfRequest.result_code">
<td><h3 id="WlanFullmacImplIfcEapolConfRequest.result_code" class="add-link hide-from-toc">1</h3></td>
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#EapolTxResult'>EapolTxResult</a></code>
            </td>
            <td><p>The result of the transmission. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcEapolConfRequest.dst_addr">
<td><h3 id="WlanFullmacImplIfcEapolConfRequest.dst_addr" class="add-link hide-from-toc">2</h3></td>
            <td><code>dst_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>This value corresponds to the dst_addr in the EapolTxRequest we're confirming.
IEEE 802.11-2020 does not include this field, but we need it to disambiguate
if multiple EAPoL handshakes are ongoing.
Required.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcEapolIndRequest  {#WlanFullmacImplIfcEapolIndRequest data-text="WlanFullmacImplIfcEapolIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=471)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcEapolIndRequest.src_addr">
<td><h3 id="WlanFullmacImplIfcEapolIndRequest.src_addr" class="add-link hide-from-toc">1</h3></td>
            <td><code>src_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The address of the sender. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcEapolIndRequest.dst_addr">
<td><h3 id="WlanFullmacImplIfcEapolIndRequest.dst_addr" class="add-link hide-from-toc">2</h3></td>
            <td><code>dst_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The address of the intended destination. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcEapolIndRequest.data">
<td><h3 id="WlanFullmacImplIfcEapolIndRequest.data" class="add-link hide-from-toc">3</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The bytes of the EAPoL frame data. Required.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcOnPmkAvailableRequest  {#WlanFullmacImplIfcOnPmkAvailableRequest data-text="WlanFullmacImplIfcOnPmkAvailableRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=480)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcOnPmkAvailableRequest.pmk">
<td><h3 id="WlanFullmacImplIfcOnPmkAvailableRequest.pmk" class="add-link hide-from-toc">1</h3></td>
            <td><code>pmk</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The pairwise master key bytes. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcOnPmkAvailableRequest.pmkid">
<td><h3 id="WlanFullmacImplIfcOnPmkAvailableRequest.pmkid" class="add-link hide-from-toc">2</h3></td>
            <td><code>pmkid</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The PMK IDs. Required.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcOnScanEndRequest  {#WlanFullmacImplIfcOnScanEndRequest data-text="WlanFullmacImplIfcOnScanEndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=321)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcOnScanEndRequest.txn_id">
<td><h3 id="WlanFullmacImplIfcOnScanEndRequest.txn_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcOnScanEndRequest.code">
<td><h3 id="WlanFullmacImplIfcOnScanEndRequest.code" class="add-link hide-from-toc">2</h3></td>
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#WlanScanResult'>WlanScanResult</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplIfcOnScanResultRequest  {#WlanFullmacImplIfcOnScanResultRequest data-text="WlanFullmacImplIfcOnScanResultRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=314)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcOnScanResultRequest.txn_id">
<td><h3 id="WlanFullmacImplIfcOnScanResultRequest.txn_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcOnScanResultRequest.timestamp_nanos">
<td><h3 id="WlanFullmacImplIfcOnScanResultRequest.timestamp_nanos" class="add-link hide-from-toc">2</h3></td>
            <td><code>timestamp_nanos</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcOnScanResultRequest.bss">
<td><h3 id="WlanFullmacImplIfcOnScanResultRequest.bss" class="add-link hide-from-toc">3</h3></td>
            <td><code>bss</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#BssDescription'>BssDescription</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplIfcRoamConfRequest  {#WlanFullmacImplIfcRoamConfRequest data-text="WlanFullmacImplIfcRoamConfRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=334)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcRoamConfRequest.selected_bssid">
<td><h3 id="WlanFullmacImplIfcRoamConfRequest.selected_bssid" class="add-link hide-from-toc">1</h3></td>
            <td><code>selected_bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>BSSID of the target BSS. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcRoamConfRequest.status_code">
<td><h3 id="WlanFullmacImplIfcRoamConfRequest.status_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>status_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#StatusCode'>StatusCode</a></code>
            </td>
            <td><p>Result of the roam attempt. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcRoamConfRequest.original_association_maintained">
<td><h3 id="WlanFullmacImplIfcRoamConfRequest.original_association_maintained" class="add-link hide-from-toc">3</h3></td>
            <td><code>original_association_maintained</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the original BSS association has been maintained through the roam attempt. Required.
A successful roam always incurs disassociation from the original BSS, so if <code>status_code</code> is
success then this field must be set to false; a roam failure typically incurs disassociation
from the original BSS, but may not in some cases (e.g. in some Fast BSS Transition scenarios).</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcRoamConfRequest.target_bss_authenticated">
<td><h3 id="WlanFullmacImplIfcRoamConfRequest.target_bss_authenticated" class="add-link hide-from-toc">4</h3></td>
            <td><code>target_bss_authenticated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the client is authenticated with the target BSS. If <code>status_code</code> is success, then
this field must be set to true; if the roam attempt failed, this field may be true or false.
This allows higher layers to decide how to clean up connection state after a failed roam
attempt.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcRoamConfRequest.association_id">
<td><h3 id="WlanFullmacImplIfcRoamConfRequest.association_id" class="add-link hide-from-toc">5</h3></td>
            <td><code>association_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Association ID for this association with the AP. Required if <code>status_code</code> is success.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcRoamConfRequest.association_ies">
<td><h3 id="WlanFullmacImplIfcRoamConfRequest.association_ies" class="add-link hide-from-toc">6</h3></td>
            <td><code>association_ies</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>IEs for this association with the AP. Required if <code>status_code</code> is success.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcRoamResultIndRequest  {#WlanFullmacImplIfcRoamResultIndRequest data-text="WlanFullmacImplIfcRoamResultIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=373)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcRoamResultIndRequest.selected_bssid">
<td><h3 id="WlanFullmacImplIfcRoamResultIndRequest.selected_bssid" class="add-link hide-from-toc">1</h3></td>
            <td><code>selected_bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>BSSID of the target BSS. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcRoamResultIndRequest.status_code">
<td><h3 id="WlanFullmacImplIfcRoamResultIndRequest.status_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>status_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#StatusCode'>StatusCode</a></code>
            </td>
            <td><p>Result of the roam attempt. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcRoamResultIndRequest.original_association_maintained">
<td><h3 id="WlanFullmacImplIfcRoamResultIndRequest.original_association_maintained" class="add-link hide-from-toc">3</h3></td>
            <td><code>original_association_maintained</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the original BSS association has been maintained through the roam attempt. Required.
A successful roam always incurs disassociation from the original BSS, so if <code>status_code</code> is
success then this field must be set to false; a roam failure typically incurs disassociation
from the original BSS, but may not in some cases (e.g. in some Fast BSS Transition scenarios).</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcRoamResultIndRequest.target_bss_authenticated">
<td><h3 id="WlanFullmacImplIfcRoamResultIndRequest.target_bss_authenticated" class="add-link hide-from-toc">4</h3></td>
            <td><code>target_bss_authenticated</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the client is authenticated with the target BSS. If <code>status_code</code> is success, then
this field must be set to true; if the roam attempt failed, this field may be true or false.
This allows higher layers to decide how to clean up connection state after a failed roam
attempt.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcRoamResultIndRequest.association_id">
<td><h3 id="WlanFullmacImplIfcRoamResultIndRequest.association_id" class="add-link hide-from-toc">5</h3></td>
            <td><code>association_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Association ID for this association with the AP. Required if <code>status_code</code> is success.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcRoamResultIndRequest.association_ies">
<td><h3 id="WlanFullmacImplIfcRoamResultIndRequest.association_ies" class="add-link hide-from-toc">6</h3></td>
            <td><code>association_ies</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>IEs for this association with the AP. Required if <code>status_code</code> is success.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcRoamStartIndRequest  {#WlanFullmacImplIfcRoamStartIndRequest data-text="WlanFullmacImplIfcRoamStartIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=356)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcRoamStartIndRequest.selected_bssid">
<td><h3 id="WlanFullmacImplIfcRoamStartIndRequest.selected_bssid" class="add-link hide-from-toc">1</h3></td>
            <td><code>selected_bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>BSSID of the target BSS. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcRoamStartIndRequest.selected_bss">
<td><h3 id="WlanFullmacImplIfcRoamStartIndRequest.selected_bss" class="add-link hide-from-toc">2</h3></td>
            <td><code>selected_bss</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#BssDescription'>BssDescription</a></code>
            </td>
            <td><p>Full BSS description of the target BSS. Required.
If the data in BssDescription is incorrect or incomplete, the roam cannot succeed,
because higher layers will not be able to complete required actions (e.g. SAE).</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcRoamStartIndRequest.original_association_maintained">
<td><h3 id="WlanFullmacImplIfcRoamStartIndRequest.original_association_maintained" class="add-link hide-from-toc">3</h3></td>
            <td><code>original_association_maintained</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the original BSS association has been maintained at the start of a roam attempt.
Required. 802.11 dictates that a STA can only be associated with a single BSS, so a roam
attempt typically incurs disassociation at the start of the roam attempt. However,
802.11 also provides a mechanism (i.e. Fast BSS Transition) that allows a device to
maintain association with the original BSS while establishing authentication with the
target BSS, in order to avoid losing the original association if authentication with the
target BSS fails.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcSaeHandshakeIndRequest  {#WlanFullmacImplIfcSaeHandshakeIndRequest data-text="WlanFullmacImplIfcSaeHandshakeIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=486)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcSaeHandshakeIndRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplIfcSaeHandshakeIndRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplIfcStartConfRequest  {#WlanFullmacImplIfcStartConfRequest data-text="WlanFullmacImplIfcStartConfRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=442)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcStartConfRequest.result_code">
<td><h3 id="WlanFullmacImplIfcStartConfRequest.result_code" class="add-link hide-from-toc">1</h3></td>
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#StartResult'>StartResult</a></code>
            </td>
            <td><p>The result of the StartBss request. Required.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcStopConfRequest  {#WlanFullmacImplIfcStopConfRequest data-text="WlanFullmacImplIfcStopConfRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=447)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcStopConfRequest.result_code">
<td><h3 id="WlanFullmacImplIfcStopConfRequest.result_code" class="add-link hide-from-toc">1</h3></td>
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#StopResult'>StopResult</a></code>
            </td>
            <td><p>The result of the StopBss request. Required.</p>
</td>
        </tr>
</table>

### WlanFullmacImplInitRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImplInitRequest data-text="WlanFullmacImplInitRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=527)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplInitRequest.ifc">
<td><h3 id="WlanFullmacImplInitRequest.ifc" class="add-link hide-from-toc">1</h3></td>
            <td><code>ifc</code></td>
            <td>
                <code>client_end:<a class='link' href='#WlanFullmacImplIfc'>WlanFullmacImplIfc</a></code>
            </td>
            <td><p>The WlanFullmacImplifc client end.
Required.</p>
</td>
        </tr>
</table>

### WlanFullmacImplOnLinkStateChangedRequest  {#WlanFullmacImplOnLinkStateChangedRequest data-text="WlanFullmacImplOnLinkStateChangedRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=696)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplOnLinkStateChangedRequest.online">
<td><h3 id="WlanFullmacImplOnLinkStateChangedRequest.online" class="add-link hide-from-toc">1</h3></td>
            <td><code>online</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplReconnectRequest  {#WlanFullmacImplReconnectRequest data-text="WlanFullmacImplReconnectRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=606)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplReconnectRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplReconnectRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplRoamRequest  {#WlanFullmacImplRoamRequest data-text="WlanFullmacImplRoamRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=610)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplRoamRequest.selected_bss">
<td><h3 id="WlanFullmacImplRoamRequest.selected_bss" class="add-link hide-from-toc">1</h3></td>
            <td><code>selected_bss</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#BssDescription'>BssDescription</a></code>
            </td>
            <td><p>Full BSS description of the target BSS. Required.
If the data in BssDescription is incorrect or incomplete, the roam cannot succeed,
because higher layers will not be able to complete required actions (e.g. SAE).</p>
</td>
        </tr>
</table>

### WlanFullmacImplSaeHandshakeRespRequest  {#WlanFullmacImplSaeHandshakeRespRequest data-text="WlanFullmacImplSaeHandshakeRespRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=669)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplSaeHandshakeRespRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplSaeHandshakeRespRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The peer's MAC address. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplSaeHandshakeRespRequest.status_code">
<td><h3 id="WlanFullmacImplSaeHandshakeRespRequest.status_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>status_code</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#StatusCode'>StatusCode</a></code>
            </td>
            <td><p>The status of the SAE handshake. Required.</p>
</td>
        </tr>
</table>

### WlanFullmacImplSetKeysRequest  {#WlanFullmacImplSetKeysRequest data-text="WlanFullmacImplSetKeysRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=650)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplSetKeysRequest.keylist">
<td><h3 id="WlanFullmacImplSetKeysRequest.keylist" class="add-link hide-from-toc">1</h3></td>
            <td><code>keylist</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanKeyConfig'>WlanKeyConfig</a>&gt;:4</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplStartBssRequest  {#WlanFullmacImplStartBssRequest data-text="WlanFullmacImplStartBssRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=633)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplStartBssRequest.ssid">
<td><h3 id="WlanFullmacImplStartBssRequest.ssid" class="add-link hide-from-toc">1</h3></td>
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#CSsid'>CSsid</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplStartBssRequest.bss_type">
<td><h3 id="WlanFullmacImplStartBssRequest.bss_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#BssType'>BssType</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplStartBssRequest.beacon_period">
<td><h3 id="WlanFullmacImplStartBssRequest.beacon_period" class="add-link hide-from-toc">3</h3></td>
            <td><code>beacon_period</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplStartBssRequest.dtim_period">
<td><h3 id="WlanFullmacImplStartBssRequest.dtim_period" class="add-link hide-from-toc">4</h3></td>
            <td><code>dtim_period</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplStartBssRequest.channel">
<td><h3 id="WlanFullmacImplStartBssRequest.channel" class="add-link hide-from-toc">5</h3></td>
            <td><code>channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplStartBssRequest.rsne">
<td><h3 id="WlanFullmacImplStartBssRequest.rsne" class="add-link hide-from-toc">6</h3></td>
            <td><code>rsne</code></td>
            <td>
                <code>vector&lt;uint8&gt;:257</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplStartBssRequest.vendor_ie">
<td><h3 id="WlanFullmacImplStartBssRequest.vendor_ie" class="add-link hide-from-toc">7</h3></td>
            <td><code>vendor_ie</code></td>
            <td>
                <code>vector&lt;uint8&gt;:514</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplStartScanRequest  {#WlanFullmacImplStartScanRequest data-text="WlanFullmacImplStartScanRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=561)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplStartScanRequest.txn_id">
<td><h3 id="WlanFullmacImplStartScanRequest.txn_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique transaction id (will be indicated in corresponding scan results).</p>
</td>
        </tr>
        <tr id="WlanFullmacImplStartScanRequest.scan_type">
<td><h3 id="WlanFullmacImplStartScanRequest.scan_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>scan_type</code></td>
            <td>
                <code><a class='link' href='#WlanScanType'>WlanScanType</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplStartScanRequest.channels">
<td><h3 id="WlanFullmacImplStartScanRequest.channels" class="add-link hide-from-toc">3</h3></td>
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;uint8&gt;:256</code>
            </td>
            <td><p>List of channels to scan on. An empty list of channels will cause a
scan request to immediately return a OnScanEnd with code INVALID_ARGS.</p>
<p>Invalid channel numbers will be silently ignored. The validity of a channel
number depends on the current regulatory region, and a FullMAC driver cannot
always determine the region setting. This is especially the case when
firmware changes the region setting dynamically.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplStartScanRequest.ssids">
<td><h3 id="WlanFullmacImplStartScanRequest.ssids" class="add-link hide-from-toc">4</h3></td>
            <td><code>ssids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#CSsid'>CSsid</a>&gt;</code>
            </td>
            <td><p>List of SSIDs to scan for. An empty list of ssids is the same as specifying
a list containing only the wildcard SSID.</p>
<p>There is no limit on the number of SSIDs specified. A large number of
SSIDs may result in extended scan times because of hardware limitations on
the number of SSIDs permitted per scan request and the technical limitation
in IEEE 802.11-2016 that limits the number of SSIDs in a single Probe Request
frame to ieee80211.SSID_LIST_MAX SSIDs.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplStartScanRequest.min_channel_time">
<td><h3 id="WlanFullmacImplStartScanRequest.min_channel_time" class="add-link hide-from-toc">5</h3></td>
            <td><code>min_channel_time</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum amount of time in msecs spent on a channel during scan.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplStartScanRequest.max_channel_time">
<td><h3 id="WlanFullmacImplStartScanRequest.max_channel_time" class="add-link hide-from-toc">6</h3></td>
            <td><code>max_channel_time</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum amount of time in msecs spent on a channel during scan.</p>
</td>
        </tr>
</table>

### WlanFullmacImplStopBssRequest  {#WlanFullmacImplStopBssRequest data-text="WlanFullmacImplStopBssRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=642)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplStopBssRequest.ssid">
<td><h3 id="WlanFullmacImplStopBssRequest.ssid" class="add-link hide-from-toc">1</h3></td>
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#CSsid'>CSsid</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_Init_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImpl_Init_Response data-text="WlanFullmacImpl_Init_Response"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=531)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_Init_Response.sme_channel">
<td><h3 id="WlanFullmacImpl_Init_Response.sme_channel" class="add-link hide-from-toc">1</h3></td>
            <td><code>sme_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td><p>The SME server end channel.
Required.</p>
</td>
        </tr>
</table>

### WlanFullmacImpl_Query_Response  {#WlanFullmacImpl_Query_Response data-text="WlanFullmacImpl_Query_Response"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=539)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_Query_Response.sta_addr">
<td><h3 id="WlanFullmacImpl_Query_Response.sta_addr" class="add-link hide-from-toc">1</h3></td>
            <td><code>sta_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>Station address. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImpl_Query_Response.role">
<td><h3 id="WlanFullmacImpl_Query_Response.role" class="add-link hide-from-toc">2</h3></td>
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanMacRole'>WlanMacRole</a></code>
            </td>
            <td><p>MAC role. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImpl_Query_Response.band_caps">
<td><h3 id="WlanFullmacImpl_Query_Response.band_caps" class="add-link hide-from-toc">3</h3></td>
            <td><code>band_caps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanFullmacBandCapability'>WlanFullmacBandCapability</a>&gt;:16</code>
            </td>
            <td><p>Supported bands. Required.</p>
</td>
        </tr>
</table>


## **UNIONS**

### WlanFullmacImpl_GetIfaceCounterStats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_GetIfaceCounterStats_Result data-text="WlanFullmacImpl_GetIfaceCounterStats_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=662)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_GetIfaceCounterStats_Result.response">
<td><h3 id="WlanFullmacImpl_GetIfaceCounterStats_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_GetIfaceCounterStats_Response'>WlanFullmacImpl_GetIfaceCounterStats_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_GetIfaceCounterStats_Result.err">
<td><h3 id="WlanFullmacImpl_GetIfaceCounterStats_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_GetIfaceHistogramStats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_GetIfaceHistogramStats_Result data-text="WlanFullmacImpl_GetIfaceHistogramStats_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=665)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_GetIfaceHistogramStats_Result.response">
<td><h3 id="WlanFullmacImpl_GetIfaceHistogramStats_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_GetIfaceHistogramStats_Response'>WlanFullmacImpl_GetIfaceHistogramStats_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_GetIfaceHistogramStats_Result.err">
<td><h3 id="WlanFullmacImpl_GetIfaceHistogramStats_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_Init_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImpl_Init_Result data-text="WlanFullmacImpl_Init_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=531)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_Init_Result.response">
<td><h3 id="WlanFullmacImpl_Init_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_Init_Response'>WlanFullmacImpl_Init_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_Init_Result.err">
<td><h3 id="WlanFullmacImpl_Init_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_QueryMacSublayerSupport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_QueryMacSublayerSupport_Result data-text="WlanFullmacImpl_QueryMacSublayerSupport_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=550)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_QueryMacSublayerSupport_Result.response">
<td><h3 id="WlanFullmacImpl_QueryMacSublayerSupport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_QueryMacSublayerSupport_Response'>WlanFullmacImpl_QueryMacSublayerSupport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_QueryMacSublayerSupport_Result.err">
<td><h3 id="WlanFullmacImpl_QueryMacSublayerSupport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_QuerySecuritySupport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_QuerySecuritySupport_Result data-text="WlanFullmacImpl_QuerySecuritySupport_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=553)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_QuerySecuritySupport_Result.response">
<td><h3 id="WlanFullmacImpl_QuerySecuritySupport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_QuerySecuritySupport_Response'>WlanFullmacImpl_QuerySecuritySupport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_QuerySecuritySupport_Result.err">
<td><h3 id="WlanFullmacImpl_QuerySecuritySupport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_QuerySpectrumManagementSupport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_QuerySpectrumManagementSupport_Result data-text="WlanFullmacImpl_QuerySpectrumManagementSupport_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=556)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_QuerySpectrumManagementSupport_Result.response">
<td><h3 id="WlanFullmacImpl_QuerySpectrumManagementSupport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_QuerySpectrumManagementSupport_Response'>WlanFullmacImpl_QuerySpectrumManagementSupport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_QuerySpectrumManagementSupport_Result.err">
<td><h3 id="WlanFullmacImpl_QuerySpectrumManagementSupport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_Query_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_Query_Result data-text="WlanFullmacImpl_Query_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=539)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_Query_Result.response">
<td><h3 id="WlanFullmacImpl_Query_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_Query_Response'>WlanFullmacImpl_Query_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_Query_Result.err">
<td><h3 id="WlanFullmacImpl_Query_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="WLAN_FULLMAC_MAX_HISTOGRAMS_PER_TYPE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=271">WLAN_FULLMAC_MAX_HISTOGRAMS_PER_TYPE</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>For each histogram type (e.g. RSSI), there can be multiple histograms up to this limit. For
example, an interface might have 1 histogram for station-wide RSSI, but also 1 for each of the
antennas used by the interface.</p>
</td>
        </tr>
        <tr id="WLAN_FULLMAC_MAX_NOISE_FLOOR_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=161">WLAN_FULLMAC_MAX_NOISE_FLOOR_SAMPLES</a></td>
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
        <tr id="WLAN_FULLMAC_MAX_RSSI_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=165">WLAN_FULLMAC_MAX_RSSI_SAMPLES</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>RSSI values range from -255 to -1 dBm.</p>
</td>
        </tr>
        <tr id="WLAN_FULLMAC_MAX_RX_RATE_INDEX_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=163">WLAN_FULLMAC_MAX_RX_RATE_INDEX_SAMPLES</a></td>
                <td>
                    <code>196</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Size of RX_RATE_INDEX lookup table (see comments in RxRateIndexHistogram).</p>
</td>
        </tr>
        <tr id="WLAN_FULLMAC_MAX_SNR_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=167">WLAN_FULLMAC_MAX_SNR_SAMPLES</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>SNR values range from 0 to 255 dB.</p>
</td>
        </tr>
        <tr id="WLAN_FULLMAC_NUM_RATES_AC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=281">WLAN_FULLMAC_NUM_RATES_AC</a></td>
                <td>
                    <code>120</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The number of 802.11AC rates in the WlanFullmacRxRateIndexHistogram lookup table.</p>
</td>
        </tr>
        <tr id="WLAN_FULLMAC_NUM_RATES_B">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=275">WLAN_FULLMAC_NUM_RATES_B</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The number of 802.11B rates in the WlanFullmacRxRateIndexHistogram lookup table.</p>
</td>
        </tr>
        <tr id="WLAN_FULLMAC_NUM_RATES_G">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=277">WLAN_FULLMAC_NUM_RATES_G</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The number of 802.11G rates in the WlanFullmacRxRateIndexHistogram lookup table.</p>
</td>
        </tr>
        <tr id="WLAN_FULLMAC_NUM_RATES_N">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=279">WLAN_FULLMAC_NUM_RATES_N</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The number of 802.11N rates in the WlanFullmacRxRateIndexHistogram lookup table.</p>
</td>
        </tr>
        <tr id="WLAN_MAX_KEYLIST_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=27">WLAN_MAX_KEYLIST_SIZE</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="WLAN_VIE_MAX_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=18">WLAN_VIE_MAX_LEN</a></td>
                <td>
                    <code>514</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Max length for vendor IEs to be added to the association request. This is currently
used for WPA.</p>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=701)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="wlan_fullmac_impl">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=702">wlan_fullmac_impl</a></td>
            <td>
                <code>fuchsia.wlan.fullmac/WlanFullmacImpl</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
