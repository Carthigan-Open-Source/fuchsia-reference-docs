<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.wlan.fullmac

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## WlanFullmacImpl {#WlanFullmacImpl}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=397)*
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

### GetApfPacketFilterEnabled {#WlanFullmacImpl.GetApfPacketFilterEnabled}




#### Request {#WlanFullmacImpl.GetApfPacketFilterEnabled_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.GetApfPacketFilterEnabled_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_GetApfPacketFilterEnabled_Result'>WlanFullmacImpl_GetApfPacketFilterEnabled_Result</a></code>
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

### GetIfaceStats {#WlanFullmacImpl.GetIfaceStats}




#### Request {#WlanFullmacImpl.GetIfaceStats_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.GetIfaceStats_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_GetIfaceStats_Result'>WlanFullmacImpl_GetIfaceStats_Result</a></code>
            </td>
        </tr>
</table>

### GetScheduledScanEnabled {#WlanFullmacImpl.GetScheduledScanEnabled}

<p>Returns the transaction IDs of any currently active scheduled scans.</p>



#### Request {#WlanFullmacImpl.GetScheduledScanEnabled_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.GetScheduledScanEnabled_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_GetScheduledScanEnabled_Result'>WlanFullmacImpl_GetScheduledScanEnabled_Result</a></code>
            </td>
        </tr>
</table>

### GetSignalReport {#WlanFullmacImpl.GetSignalReport}




#### Request {#WlanFullmacImpl.GetSignalReport_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.GetSignalReport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_GetSignalReport_Result'>WlanFullmacImpl_GetSignalReport_Result</a></code>
            </td>
        </tr>
</table>

### Init {#WlanFullmacImpl.Init}

<p>Initialize the FullMAC driver. This is the first request that the platform will make to the
FullMAC driver.</p>
<p>On initialization, MLME provides the client end to the WlanFullmacImplIfc protocol. The
driver must return the SME server end channel, which is used internally by the platform.
Typically, the SME server end channel is given to the FullMAC driver by
fuchsia.wlan.phy/WlanPhy.CreateIface.</p>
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

### InstallApfPacketFilter {#WlanFullmacImpl.InstallApfPacketFilter}

<p>Installs an APF program, replacing an existing program if present. This method does not
enable the program.</p>



#### Request {#WlanFullmacImpl.InstallApfPacketFilter_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplInstallApfPacketFilterRequest'>WlanFullmacImplInstallApfPacketFilterRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.InstallApfPacketFilter_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_InstallApfPacketFilter_Result'>WlanFullmacImpl_InstallApfPacketFilter_Result</a></code>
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

### QueryApfPacketFilterSupport {#WlanFullmacImpl.QueryApfPacketFilterSupport}




#### Request {#WlanFullmacImpl.QueryApfPacketFilterSupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.QueryApfPacketFilterSupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_QueryApfPacketFilterSupport_Result'>WlanFullmacImpl_QueryApfPacketFilterSupport_Result</a></code>
            </td>
        </tr>
</table>

### QueryRssiMonitorSupport {#WlanFullmacImpl.QueryRssiMonitorSupport}




#### Request {#WlanFullmacImpl.QueryRssiMonitorSupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.QueryRssiMonitorSupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_QueryRssiMonitorSupport_Result'>WlanFullmacImpl_QueryRssiMonitorSupport_Result</a></code>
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

### QueryTelemetrySupport {#WlanFullmacImpl.QueryTelemetrySupport}




#### Request {#WlanFullmacImpl.QueryTelemetrySupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.QueryTelemetrySupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_QueryTelemetrySupport_Result'>WlanFullmacImpl_QueryTelemetrySupport_Result</a></code>
            </td>
        </tr>
</table>

### ReadApfPacketFilterData {#WlanFullmacImpl.ReadApfPacketFilterData}

<p>Fetches a consistent snapshot of the entire APF program and working
memory buffer and returns it to the host. The returned buffer contains
both code and data. Its length must match the most recently returned
QueryPacketFilterSupport().max_filter_length.</p>
<p>While the snapshot is being fetched, the APF interpreter must not execute
and all incoming packets must be passed to the host as if there was no
APF program installed.</p>



#### Request {#WlanFullmacImpl.ReadApfPacketFilterData_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.ReadApfPacketFilterData_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_ReadApfPacketFilterData_Result'>WlanFullmacImpl_ReadApfPacketFilterData_Result</a></code>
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

### SetApfPacketFilterEnabled {#WlanFullmacImpl.SetApfPacketFilterEnabled}




#### Request {#WlanFullmacImpl.SetApfPacketFilterEnabled_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplSetApfPacketFilterEnabledRequest'>WlanFullmacImplSetApfPacketFilterEnabledRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.SetApfPacketFilterEnabled_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_SetApfPacketFilterEnabled_Result'>WlanFullmacImpl_SetApfPacketFilterEnabled_Result</a></code>
            </td>
        </tr>
</table>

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

### SetMacAddress {#WlanFullmacImpl.SetMacAddress}

<p>Sets the MAC address for the interface, which may be retrieved via the Query() method. To
reset to the default/factory MAC address, use the Query() method to retrieve the <code>factory_addr</code>,
and pass that value to this method.</p>



#### Request {#WlanFullmacImpl.SetMacAddress_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>mac_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.SetMacAddress_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_SetMacAddress_Result'>WlanFullmacImpl_SetMacAddress_Result</a></code>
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

### StartRssiMonitor {#WlanFullmacImpl.StartRssiMonitor}

<p>Configures a monitoring threshold for connection RSSI.</p>
<p>When an RSSI is detected less than <code>min_rssi_dbm</code> or above <code>max_rssi_dbm</code>
it is reported by WlanFullmacImplIfc::OnRssiThresholdBreached.</p>
<p>Calling StartRssiMonitor multiple times will replace the monitoring
threshold with the latest provided values.</p>
<p>RSSI monitoring halts when StopRssiMonitor is called, or automatically
on connection loss.</p>



#### Request {#WlanFullmacImpl.StartRssiMonitor_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplStartRssiMonitorRequest'>WlanFullmacImplStartRssiMonitorRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.StartRssiMonitor_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_StartRssiMonitor_Result'>WlanFullmacImpl_StartRssiMonitor_Result</a></code>
            </td>
        </tr>
</table>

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

### StartScheduledScan {#WlanFullmacImpl.StartScheduledScan}

<p>Starts scheduled scanning.</p>



#### Request {#WlanFullmacImpl.StartScheduledScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplStartScheduledScanRequest'>WlanFullmacImplStartScheduledScanRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.StartScheduledScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_StartScheduledScan_Result'>WlanFullmacImpl_StartScheduledScan_Result</a></code>
            </td>
        </tr>
</table>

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

### StopRssiMonitor {#WlanFullmacImpl.StopRssiMonitor}




#### Request {#WlanFullmacImpl.StopRssiMonitor_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.StopRssiMonitor_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_StopRssiMonitor_Result'>WlanFullmacImpl_StopRssiMonitor_Result</a></code>
            </td>
        </tr>
</table>

### StopScheduledScan {#WlanFullmacImpl.StopScheduledScan}

<p>Stops scheduled scanning.</p>
<p>The successful return value indicates that the scan has been stopped.
The driver will NOT send an <code>OnScheduledScanStoppedByFirmware</code> event in response to this call.
<code>OnScheduledScanStoppedByFirmware</code> is reserved for firmware-initiated stops or errors.</p>



#### Request {#WlanFullmacImpl.StopScheduledScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplStopScheduledScanRequest'>WlanFullmacImplStopScheduledScanRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImpl.StopScheduledScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_StopScheduledScan_Result'>WlanFullmacImpl_StopScheduledScan_Result</a></code>
            </td>
        </tr>
</table>

### WmmStatusReq {#WlanFullmacImpl.WmmStatusReq}




#### Request {#WlanFullmacImpl.WmmStatusReq_Request}

&lt;EMPTY&gt;


#### Response {#WlanFullmacImpl.WmmStatusReq_Response}

&lt;EMPTY&gt;

## WlanFullmacImplIfc {#WlanFullmacImplIfc}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=170)*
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

### OnMichaelMicFailure {#WlanFullmacImplIfc.OnMichaelMicFailure}

<p>Reports a Michael MIC failure on a received TKIP frame
(IEEE 802.11-2020 6.3.21.1).</p>



#### Request {#WlanFullmacImplIfc.OnMichaelMicFailure_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcOnMichaelMicFailureRequest'>WlanFullmacImplIfcOnMichaelMicFailureRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanFullmacImplIfc.OnMichaelMicFailure_Response}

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

### OnRssiThresholdBreached {#WlanFullmacImplIfc.OnRssiThresholdBreached}

<p>Report that the monitored RSSI crossed a configured threshold.</p>



#### Request {#WlanFullmacImplIfc.OnRssiThresholdBreached_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcOnRssiThresholdBreachedRequest'>WlanFullmacImplIfcOnRssiThresholdBreachedRequest</a></code>
            </td>
        </tr>
</table>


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

### OnScheduledScanMatchesAvailable {#WlanFullmacImplIfc.OnScheduledScanMatchesAvailable}

<p>Indicates to MLME that an individual scan within the scheduled scan plan has been completed
and results are available.</p>



#### Request {#WlanFullmacImplIfc.OnScheduledScanMatchesAvailable_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcOnScheduledScanMatchesAvailableRequest'>WlanFullmacImplIfcOnScheduledScanMatchesAvailableRequest</a></code>
            </td>
        </tr>
</table>


### OnScheduledScanStoppedByFirmware {#WlanFullmacImplIfc.OnScheduledScanStoppedByFirmware}

<p>Indicates to MLME that scheduled scanning has been stopped by the firmware.</p>



#### Request {#WlanFullmacImplIfc.OnScheduledScanStoppedByFirmware_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImplIfcOnScheduledScanStoppedByFirmwareRequest'>WlanFullmacImplIfcOnScheduledScanStoppedByFirmwareRequest</a></code>
            </td>
        </tr>
</table>


### OnWmmStatusResp {#WlanFullmacImplIfc.OnWmmStatusResp}




#### Request {#WlanFullmacImplIfc.OnWmmStatusResp_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
        </tr>
        <tr>
            <td><code>wmm_params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.driver/'>fuchsia.wlan.driver</a>/<a class='link' href='../fuchsia.wlan.driver/#WlanWmmParameters'>WlanWmmParameters</a></code>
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


## **STRUCTS**

### WlanFullmacChannelSwitchInfo  {#WlanFullmacChannelSwitchInfo data-text="WlanFullmacChannelSwitchInfo"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=162)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacChannelSwitchInfo.new_primary_channel">
            <td><code>new_primary_channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ChannelNumber'>ChannelNumber</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacChannelSwitchInfo.bandwidth">
            <td><code>bandwidth</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ChannelBandwidth'>ChannelBandwidth</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanFullmacChannelSwitchInfo.vht_secondary_80_channel">
            <td><code>vht_secondary_80_channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ChannelNumber'>ChannelNumber</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacImpl_GetIfaceHistogramStats_Response  {#WlanFullmacImpl_GetIfaceHistogramStats_Response data-text="WlanFullmacImpl_GetIfaceHistogramStats_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=595)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacImpl_GetIfaceHistogramStats_Response.stats">
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.stats/'>fuchsia.wlan.stats</a>/<a class='link' href='../fuchsia.wlan.stats/#IfaceHistogramStats'>IfaceHistogramStats</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacImpl_GetIfaceStats_Response  {#WlanFullmacImpl_GetIfaceStats_Response data-text="WlanFullmacImpl_GetIfaceStats_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=592)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacImpl_GetIfaceStats_Response.stats">
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.stats/'>fuchsia.wlan.stats</a>/<a class='link' href='../fuchsia.wlan.stats/#IfaceStats'>IfaceStats</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanFullmacImpl_InstallApfPacketFilter_Response  {#WlanFullmacImpl_InstallApfPacketFilter_Response data-text="WlanFullmacImpl_InstallApfPacketFilter_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=645)*

&lt;EMPTY&gt;

### WlanFullmacImpl_SetApfPacketFilterEnabled_Response  {#WlanFullmacImpl_SetApfPacketFilterEnabled_Response data-text="WlanFullmacImpl_SetApfPacketFilterEnabled_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=659)*

&lt;EMPTY&gt;

### WlanFullmacImpl_SetMacAddress_Response  {#WlanFullmacImpl_SetMacAddress_Response data-text="WlanFullmacImpl_SetMacAddress_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=639)*

&lt;EMPTY&gt;

### WlanFullmacImpl_StartRssiMonitor_Response  {#WlanFullmacImpl_StartRssiMonitor_Response data-text="WlanFullmacImpl_StartRssiMonitor_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=677)*

&lt;EMPTY&gt;

### WlanFullmacImpl_StartScheduledScan_Response  {#WlanFullmacImpl_StartScheduledScan_Response data-text="WlanFullmacImpl_StartScheduledScan_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=488)*

&lt;EMPTY&gt;

### WlanFullmacImpl_StopRssiMonitor_Response  {#WlanFullmacImpl_StopRssiMonitor_Response data-text="WlanFullmacImpl_StopRssiMonitor_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=678)*

&lt;EMPTY&gt;

### WlanFullmacImpl_StopScheduledScan_Response  {#WlanFullmacImpl_StopScheduledScan_Response data-text="WlanFullmacImpl_StopScheduledScan_Response"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=496)*

&lt;EMPTY&gt;

### WlanFullmacRssiStats  {#WlanFullmacRssiStats data-text="WlanFullmacRssiStats"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=158)*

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

### WlanFullmacSetKeysResp  {#WlanFullmacSetKeysResp data-text="WlanFullmacSetKeysResp"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=32)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanFullmacSetKeysResp.statuslist">
            <td><code>statuslist</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a>&gt;:4</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### EapolTxResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EapolTxResult data-text="EapolTxResult"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=100)*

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

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=87)*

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

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=94)*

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

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=74)*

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

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=65)*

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

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=23)*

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

### WlanScanResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanScanResult data-text="WlanScanResult"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=56)*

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

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=14)*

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

### BandCapability  {#BandCapability data-text="BandCapability"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=116)*
<p>Describes parameters and capabilities for a single WlanBand.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BandCapability.band">
<td><h3 id="BandCapability.band" class="add-link hide-from-toc">1</h3></td>
            <td><code>band</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#WlanBand'>WlanBand</a></code>
            </td>
            <td><p>The values of this table apply to the band indicated in this field.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="BandCapability.basic_rates">
<td><h3 id="BandCapability.basic_rates" class="add-link hide-from-toc">2</h3></td>
            <td><code>basic_rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;:12</code>
            </td>
            <td><p>Basic rates supported in units of 500 kbit/s (as defined in
IEEE Std 802.11-2016, 9.4.2.3), e.g., 0x02 represents 1 Mbps.
The value returned by this type indicates all the non-HT rates
the device supports transmitting and receiving.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="BandCapability.ht_caps">
<td><h3 id="BandCapability.ht_caps" class="add-link hide-from-toc">3</h3></td>
            <td><code>ht_caps</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#HtCapabilities'>HtCapabilities</a></code>
            </td>
            <td><p>HT PHY mode capabilities.</p>
<p>Optional. If this field is not present, then the device does not support HT PHY mode in this
band.</p>
</td>
        </tr>
        <tr id="BandCapability.vht_caps">
<td><h3 id="BandCapability.vht_caps" class="add-link hide-from-toc">4</h3></td>
            <td><code>vht_caps</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#VhtCapabilities'>VhtCapabilities</a></code>
            </td>
            <td><p>VHT PHY mode capabilities.</p>
<p>Optional. If this field is not present, then the device does not support VHT PHY mode in
this band.</p>
</td>
        </tr>
        <tr id="BandCapability.primary_channels">
<td><h3 id="BandCapability.primary_channels" class="add-link hide-from-toc">5</h3></td>
            <td><code>primary_channels</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ChannelNumber'>ChannelNumber</a>&gt;:256</code>
            </td>
            <td><p>A list of primary channels considered valid by hardware, in the context of
regulatory information known to the device driver, at the time of its
construction during iface creation. In this context, a primary channel
means a channel which APs may transmit Beacon frames on in the current
regulatory domain.</p>
<p>This list should be used to determine efficacy of subsequent requests to
scan a subset of channels using the iface, or to determine which primary
channel to use when starting an AP.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### SaeFrame  {#SaeFrame data-text="SaeFrame"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=38)*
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

### WlanFullmacImplAssocRespRequest  {#WlanFullmacImplAssocRespRequest data-text="WlanFullmacImplAssocRespRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=552)*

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


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=544)*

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


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=501)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplConnectRequest.selected_bss">
<td><h3 id="WlanFullmacImplConnectRequest.selected_bss" class="add-link hide-from-toc">1</h3></td>
            <td><code>selected_bss</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#BssDescription'>BssDescription</a></code>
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
                <code><a class='link' href='../fuchsia.wlan.driver/'>fuchsia.wlan.driver</a>/<a class='link' href='../fuchsia.wlan.driver/#WlanKeyConfig'>WlanKeyConfig</a></code>
            </td>
            <td><p>WEP key used in the authentication exchange.
This is only populated for the WEP security type, otherwise this field is empty.</p>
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
        <tr id="WlanFullmacImplConnectRequest.wep_key_desc">
<td><h3 id="WlanFullmacImplConnectRequest.wep_key_desc" class="add-link hide-from-toc">7</h3></td>
            <td><code>wep_key_desc</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#SetKeyDescriptor'>SetKeyDescriptor</a></code>
            </td>
            <td><p>WEP key used in the authentication exchange.
This is only populated for the WEP security type, otherwise this field is empty.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplConnectRequest.owe_public_key">
<td><h3 id="WlanFullmacImplConnectRequest.owe_public_key" class="add-link hide-from-toc">8</h3></td>
            <td><code>owe_public_key</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacOwePublicKey'>WlanFullmacOwePublicKey</a></code>
            </td>
            <td><p>OWE public key used for Diffie Hellman exchange during association.
This is only populated for the OWE security type, otherwise this field is empty.</p>
</td>
        </tr>
</table>

### WlanFullmacImplDeauthRequest  {#WlanFullmacImplDeauthRequest data-text="WlanFullmacImplDeauthRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=548)*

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


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=557)*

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


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=585)*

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


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=285)*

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


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=266)*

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


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=194)*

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


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=270)*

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

### WlanFullmacImplIfcDeauthIndRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImplIfcDeauthIndRequest data-text="WlanFullmacImplIfcDeauthIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=274)*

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
        <tr id="WlanFullmacImplIfcDeauthIndRequest.wake_lease">
<td><h3 id="WlanFullmacImplIfcDeauthIndRequest.wake_lease" class="add-link hide-from-toc">4</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>Optional wake lease to prevent system suspension while the platform processes the event.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcDisassocConfRequest  {#WlanFullmacImplIfcDisassocConfRequest data-text="WlanFullmacImplIfcDisassocConfRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=294)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcDisassocConfRequest.status">
<td><h3 id="WlanFullmacImplIfcDisassocConfRequest.status" class="add-link hide-from-toc">1</h3></td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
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

### WlanFullmacImplIfcDisassocIndRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImplIfcDisassocIndRequest data-text="WlanFullmacImplIfcDisassocIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=305)*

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
        <tr id="WlanFullmacImplIfcDisassocIndRequest.wake_lease">
<td><h3 id="WlanFullmacImplIfcDisassocIndRequest.wake_lease" class="add-link hide-from-toc">4</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>Optional wake lease to prevent system suspension while the platform processes the event.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcEapolConfRequest  {#WlanFullmacImplIfcEapolConfRequest data-text="WlanFullmacImplIfcEapolConfRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=330)*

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

### WlanFullmacImplIfcEapolIndRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImplIfcEapolIndRequest data-text="WlanFullmacImplIfcEapolIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=364)*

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
        <tr id="WlanFullmacImplIfcEapolIndRequest.wake_lease">
<td><h3 id="WlanFullmacImplIfcEapolIndRequest.wake_lease" class="add-link hide-from-toc">4</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>Optional wake lease to prevent system suspension while the platform processes the event.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcOnMichaelMicFailureRequest  {#WlanFullmacImplIfcOnMichaelMicFailureRequest data-text="WlanFullmacImplIfcOnMichaelMicFailureRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=344)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcOnMichaelMicFailureRequest.peer_sta_address">
<td><h3 id="WlanFullmacImplIfcOnMichaelMicFailureRequest.peer_sta_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_sta_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>MAC address of the peer. In client mode, the connected BSSID. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImplIfcOnMichaelMicFailureRequest.key_type">
<td><h3 id="WlanFullmacImplIfcOnMichaelMicFailureRequest.key_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>key_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#KeyType'>KeyType</a></code>
            </td>
            <td><p>Type of key the failure was detected on. Only
<a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#KeyType.PAIRWISE'>KeyType.PAIRWISE</a> and
<a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#KeyType.GROUP'>KeyType.GROUP</a> are valid. Required.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcOnPmkAvailableRequest  {#WlanFullmacImplIfcOnPmkAvailableRequest data-text="WlanFullmacImplIfcOnPmkAvailableRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=375)*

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

### WlanFullmacImplIfcOnRssiThresholdBreachedRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImplIfcOnRssiThresholdBreachedRequest data-text="WlanFullmacImplIfcOnRssiThresholdBreachedRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=358)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcOnRssiThresholdBreachedRequest.cur_rssi_dbm">
<td><h3 id="WlanFullmacImplIfcOnRssiThresholdBreachedRequest.cur_rssi_dbm" class="add-link hide-from-toc">1</h3></td>
            <td><code>cur_rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcOnRssiThresholdBreachedRequest.wake_lease">
<td><h3 id="WlanFullmacImplIfcOnRssiThresholdBreachedRequest.wake_lease" class="add-link hide-from-toc">2</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>Optional wake lease to prevent system suspension while the platform processes the event.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcOnScanEndRequest  {#WlanFullmacImplIfcOnScanEndRequest data-text="WlanFullmacImplIfcOnScanEndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=179)*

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


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=172)*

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
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#BssDescription'>BssDescription</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplIfcOnScheduledScanMatchesAvailableRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImplIfcOnScheduledScanMatchesAvailableRequest data-text="WlanFullmacImplIfcOnScheduledScanMatchesAvailableRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=185)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcOnScheduledScanMatchesAvailableRequest.txn_id">
<td><h3 id="WlanFullmacImplIfcOnScheduledScanMatchesAvailableRequest.txn_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplIfcOnScheduledScanMatchesAvailableRequest.wake_lease">
<td><h3 id="WlanFullmacImplIfcOnScheduledScanMatchesAvailableRequest.wake_lease" class="add-link hide-from-toc">2</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>Optional wake lease to prevent system suspension while the platform processes the event.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcOnScheduledScanStoppedByFirmwareRequest  {#WlanFullmacImplIfcOnScheduledScanStoppedByFirmwareRequest data-text="WlanFullmacImplIfcOnScheduledScanStoppedByFirmwareRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=191)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplIfcOnScheduledScanStoppedByFirmwareRequest.txn_id">
<td><h3 id="WlanFullmacImplIfcOnScheduledScanStoppedByFirmwareRequest.txn_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplIfcRoamConfRequest  {#WlanFullmacImplIfcRoamConfRequest data-text="WlanFullmacImplIfcRoamConfRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=203)*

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

### WlanFullmacImplIfcRoamResultIndRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImplIfcRoamResultIndRequest data-text="WlanFullmacImplIfcRoamResultIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=244)*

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
        <tr id="WlanFullmacImplIfcRoamResultIndRequest.wake_lease">
<td><h3 id="WlanFullmacImplIfcRoamResultIndRequest.wake_lease" class="add-link hide-from-toc">7</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>Optional wake lease to prevent system suspension while the platform processes the event.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcRoamStartIndRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImplIfcRoamStartIndRequest data-text="WlanFullmacImplIfcRoamStartIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=225)*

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
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#BssDescription'>BssDescription</a></code>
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
        <tr id="WlanFullmacImplIfcRoamStartIndRequest.wake_lease">
<td><h3 id="WlanFullmacImplIfcRoamStartIndRequest.wake_lease" class="add-link hide-from-toc">4</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>Optional wake lease to prevent system suspension while the platform processes the event.</p>
</td>
        </tr>
</table>

### WlanFullmacImplIfcSaeHandshakeIndRequest  {#WlanFullmacImplIfcSaeHandshakeIndRequest data-text="WlanFullmacImplIfcSaeHandshakeIndRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=381)*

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


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=319)*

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


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=324)*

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


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=414)*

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

### WlanFullmacImplInstallApfPacketFilterRequest  {#WlanFullmacImplInstallApfPacketFilterRequest data-text="WlanFullmacImplInstallApfPacketFilterRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=643)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplInstallApfPacketFilterRequest.program">
<td><h3 id="WlanFullmacImplInstallApfPacketFilterRequest.program" class="add-link hide-from-toc">1</h3></td>
            <td><code>program</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplOnLinkStateChangedRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImplOnLinkStateChangedRequest data-text="WlanFullmacImplOnLinkStateChangedRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=627)*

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
        <tr id="WlanFullmacImplOnLinkStateChangedRequest.wake_lease">
<td><h3 id="WlanFullmacImplOnLinkStateChangedRequest.wake_lease" class="add-link hide-from-toc">2</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>Optional wake lease to prevent system suspension while the driver and network stack
process the link state change.</p>
</td>
        </tr>
</table>

### WlanFullmacImplReconnectRequest  {#WlanFullmacImplReconnectRequest data-text="WlanFullmacImplReconnectRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=528)*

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
        <tr id="WlanFullmacImplReconnectRequest.owe_public_key">
<td><h3 id="WlanFullmacImplReconnectRequest.owe_public_key" class="add-link hide-from-toc">2</h3></td>
            <td><code>owe_public_key</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacOwePublicKey'>WlanFullmacOwePublicKey</a></code>
            </td>
            <td><p>OWE public key used for Diffie Hellman exchange during reassociation.
This is only populated for the OWE security type, otherwise this field is empty.
Each association uses a new ephemeral key pair, so when present, this key replaces the
owe_public_key from the original Connect request.</p>
</td>
        </tr>
</table>

### WlanFullmacImplRoamRequest  {#WlanFullmacImplRoamRequest data-text="WlanFullmacImplRoamRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=538)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplRoamRequest.selected_bss">
<td><h3 id="WlanFullmacImplRoamRequest.selected_bss" class="add-link hide-from-toc">1</h3></td>
            <td><code>selected_bss</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#BssDescription'>BssDescription</a></code>
            </td>
            <td><p>Full BSS description of the target BSS. Required.
If the data in BssDescription is incorrect or incomplete, the roam cannot succeed,
because higher layers will not be able to complete required actions (e.g. SAE).</p>
</td>
        </tr>
</table>

### WlanFullmacImplSaeHandshakeRespRequest  {#WlanFullmacImplSaeHandshakeRespRequest data-text="WlanFullmacImplSaeHandshakeRespRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=600)*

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

### WlanFullmacImplSetApfPacketFilterEnabledRequest  {#WlanFullmacImplSetApfPacketFilterEnabledRequest data-text="WlanFullmacImplSetApfPacketFilterEnabledRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=657)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplSetApfPacketFilterEnabledRequest.enabled">
<td><h3 id="WlanFullmacImplSetApfPacketFilterEnabledRequest.enabled" class="add-link hide-from-toc">1</h3></td>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplSetKeysRequest  {#WlanFullmacImplSetKeysRequest data-text="WlanFullmacImplSetKeysRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=578)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplSetKeysRequest.keylist">
<td><h3 id="WlanFullmacImplSetKeysRequest.keylist" class="add-link hide-from-toc">1</h3></td>
            <td><code>keylist</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.driver/'>fuchsia.wlan.driver</a>/<a class='link' href='../fuchsia.wlan.driver/#WlanKeyConfig'>WlanKeyConfig</a>&gt;:4</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplSetKeysRequest.key_descriptors">
<td><h3 id="WlanFullmacImplSetKeysRequest.key_descriptors" class="add-link hide-from-toc">2</h3></td>
            <td><code>key_descriptors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#SetKeyDescriptor'>SetKeyDescriptor</a>&gt;:4</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplStartBssRequest  {#WlanFullmacImplStartBssRequest data-text="WlanFullmacImplStartBssRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=561)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplStartBssRequest.ssid">
<td><h3 id="WlanFullmacImplStartBssRequest.ssid" class="add-link hide-from-toc">1</h3></td>
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplStartBssRequest.bss_type">
<td><h3 id="WlanFullmacImplStartBssRequest.bss_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#BssType'>BssType</a></code>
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
        <tr id="WlanFullmacImplStartBssRequest.primary">
<td><h3 id="WlanFullmacImplStartBssRequest.primary" class="add-link hide-from-toc">5</h3></td>
            <td><code>primary</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ChannelNumber'>ChannelNumber</a></code>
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

### WlanFullmacImplStartRssiMonitorRequest  {#WlanFullmacImplStartRssiMonitorRequest data-text="WlanFullmacImplStartRssiMonitorRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=674)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplStartRssiMonitorRequest.min_rssi_dbm">
<td><h3 id="WlanFullmacImplStartRssiMonitorRequest.min_rssi_dbm" class="add-link hide-from-toc">1</h3></td>
            <td><code>min_rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplStartRssiMonitorRequest.max_rssi_dbm">
<td><h3 id="WlanFullmacImplStartRssiMonitorRequest.max_rssi_dbm" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplStartScanRequest  {#WlanFullmacImplStartScanRequest data-text="WlanFullmacImplStartScanRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=458)*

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
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ChannelNumber'>ChannelNumber</a>&gt;:256</code>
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
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a>&gt;</code>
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

### WlanFullmacImplStartScheduledScanRequest  {#WlanFullmacImplStartScheduledScanRequest data-text="WlanFullmacImplStartScheduledScanRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=485)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplStartScheduledScanRequest.txn_id">
<td><h3 id="WlanFullmacImplStartScheduledScanRequest.txn_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImplStartScheduledScanRequest.req">
<td><h3 id="WlanFullmacImplStartScheduledScanRequest.req" class="add-link hide-from-toc">2</h3></td>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#ScheduledScanRequest'>ScheduledScanRequest</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplStopBssRequest  {#WlanFullmacImplStopBssRequest data-text="WlanFullmacImplStopBssRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=570)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplStopBssRequest.ssid">
<td><h3 id="WlanFullmacImplStopBssRequest.ssid" class="add-link hide-from-toc">1</h3></td>
            <td><code>ssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#Ssid'>Ssid</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImplStopScheduledScanRequest  {#WlanFullmacImplStopScheduledScanRequest data-text="WlanFullmacImplStopScheduledScanRequest"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=494)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImplStopScheduledScanRequest.txn_id">
<td><h3 id="WlanFullmacImplStopScheduledScanRequest.txn_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>txn_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_GetApfPacketFilterEnabled_Response  {#WlanFullmacImpl_GetApfPacketFilterEnabled_Response data-text="WlanFullmacImpl_GetApfPacketFilterEnabled_Response"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=660)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_GetApfPacketFilterEnabled_Response.enabled">
<td><h3 id="WlanFullmacImpl_GetApfPacketFilterEnabled_Response.enabled" class="add-link hide-from-toc">1</h3></td>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_GetScheduledScanEnabled_Response  {#WlanFullmacImpl_GetScheduledScanEnabled_Response data-text="WlanFullmacImpl_GetScheduledScanEnabled_Response"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=498)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_GetScheduledScanEnabled_Response.active_txn_ids">
<td><h3 id="WlanFullmacImpl_GetScheduledScanEnabled_Response.active_txn_ids" class="add-link hide-from-toc">1</h3></td>
            <td><code>active_txn_ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_Init_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImpl_Init_Response data-text="WlanFullmacImpl_Init_Response"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=418)*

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

### WlanFullmacImpl_QueryApfPacketFilterSupport_Response  {#WlanFullmacImpl_QueryApfPacketFilterSupport_Response data-text="WlanFullmacImpl_QueryApfPacketFilterSupport_Response"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=450)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_QueryApfPacketFilterSupport_Response.resp">
<td><h3 id="WlanFullmacImpl_QueryApfPacketFilterSupport_Response.resp" class="add-link hide-from-toc">1</h3></td>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#ApfPacketFilterSupport'>ApfPacketFilterSupport</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_QueryRssiMonitorSupport_Response  {#WlanFullmacImpl_QueryRssiMonitorSupport_Response data-text="WlanFullmacImpl_QueryRssiMonitorSupport_Response"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=453)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_QueryRssiMonitorSupport_Response.resp">
<td><h3 id="WlanFullmacImpl_QueryRssiMonitorSupport_Response.resp" class="add-link hide-from-toc">1</h3></td>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#RssiMonitorSupport'>RssiMonitorSupport</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_QuerySecuritySupport_Response  {#WlanFullmacImpl_QuerySecuritySupport_Response data-text="WlanFullmacImpl_QuerySecuritySupport_Response"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=440)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_QuerySecuritySupport_Response.resp">
<td><h3 id="WlanFullmacImpl_QuerySecuritySupport_Response.resp" class="add-link hide-from-toc">1</h3></td>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#SecuritySupport'>SecuritySupport</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_QuerySpectrumManagementSupport_Response  {#WlanFullmacImpl_QuerySpectrumManagementSupport_Response data-text="WlanFullmacImpl_QuerySpectrumManagementSupport_Response"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=443)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_QuerySpectrumManagementSupport_Response.resp">
<td><h3 id="WlanFullmacImpl_QuerySpectrumManagementSupport_Response.resp" class="add-link hide-from-toc">1</h3></td>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#SpectrumManagementSupport'>SpectrumManagementSupport</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_QueryTelemetrySupport_Response  {#WlanFullmacImpl_QueryTelemetrySupport_Response data-text="WlanFullmacImpl_QueryTelemetrySupport_Response"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=446)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_QueryTelemetrySupport_Response.resp">
<td><h3 id="WlanFullmacImpl_QueryTelemetrySupport_Response.resp" class="add-link hide-from-toc">1</h3></td>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.stats/'>fuchsia.wlan.stats</a>/<a class='link' href='../fuchsia.wlan.stats/#TelemetrySupport'>TelemetrySupport</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_Query_Response  {#WlanFullmacImpl_Query_Response data-text="WlanFullmacImpl_Query_Response"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=426)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_Query_Response.sta_addr">
<td><h3 id="WlanFullmacImpl_Query_Response.sta_addr" class="add-link hide-from-toc">1</h3></td>
            <td><code>sta_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>Current station address. Required.</p>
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
                <code>vector&lt;<a class='link' href='#BandCapability'>BandCapability</a>&gt;:16</code>
            </td>
            <td><p>Supported bands. Required.</p>
</td>
        </tr>
        <tr id="WlanFullmacImpl_Query_Response.factory_addr">
<td><h3 id="WlanFullmacImpl_Query_Response.factory_addr" class="add-link hide-from-toc">4</h3></td>
            <td><code>factory_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>Factory mac address. Required.</p>
</td>
        </tr>
</table>

### WlanFullmacImpl_ReadApfPacketFilterData_Response  {#WlanFullmacImpl_ReadApfPacketFilterData_Response data-text="WlanFullmacImpl_ReadApfPacketFilterData_Response"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=654)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_ReadApfPacketFilterData_Response.memory">
<td><h3 id="WlanFullmacImpl_ReadApfPacketFilterData_Response.memory" class="add-link hide-from-toc">1</h3></td>
            <td><code>memory</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacOwePublicKey  {#WlanFullmacOwePublicKey data-text="WlanFullmacOwePublicKey"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=51)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacOwePublicKey.group">
<td><h3 id="WlanFullmacOwePublicKey.group" class="add-link hide-from-toc">1</h3></td>
            <td><code>group</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacOwePublicKey.key">
<td><h3 id="WlanFullmacOwePublicKey.key" class="add-link hide-from-toc">2</h3></td>
            <td><code>key</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacSignalReportIndication  {#WlanFullmacSignalReportIndication data-text="WlanFullmacSignalReportIndication"}


*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=105)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacSignalReportIndication.rssi_dbm">
<td><h3 id="WlanFullmacSignalReportIndication.rssi_dbm" class="add-link hide-from-toc">1</h3></td>
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacSignalReportIndication.snr_db">
<td><h3 id="WlanFullmacSignalReportIndication.snr_db" class="add-link hide-from-toc">2</h3></td>
            <td><code>snr_db</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacSignalReportIndication.tx_rate_500kbps">
<td><h3 id="WlanFullmacSignalReportIndication.tx_rate_500kbps" class="add-link hide-from-toc">3</h3></td>
            <td><code>tx_rate_500kbps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Transmit rate in units of 500 kbit/s, which are the units used for
Supported Rates in IEEE Std 802.11-2024 9.4.2.3.</p>
</td>
        </tr>
        <tr id="WlanFullmacSignalReportIndication.rx_rate_500kbps">
<td><h3 id="WlanFullmacSignalReportIndication.rx_rate_500kbps" class="add-link hide-from-toc">4</h3></td>
            <td><code>rx_rate_500kbps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Receive rate in units of 500 kbit/s.</p>
</td>
        </tr>
</table>


## **UNIONS**

### WlanFullmacImpl_GetApfPacketFilterEnabled_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_GetApfPacketFilterEnabled_Result data-text="WlanFullmacImpl_GetApfPacketFilterEnabled_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=660)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_GetApfPacketFilterEnabled_Result.response">
<td><h3 id="WlanFullmacImpl_GetApfPacketFilterEnabled_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_GetApfPacketFilterEnabled_Response'>WlanFullmacImpl_GetApfPacketFilterEnabled_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_GetApfPacketFilterEnabled_Result.err">
<td><h3 id="WlanFullmacImpl_GetApfPacketFilterEnabled_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_GetApfPacketFilterEnabled_Result.framework_err">
<td><h3 id="WlanFullmacImpl_GetApfPacketFilterEnabled_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_GetIfaceHistogramStats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_GetIfaceHistogramStats_Result data-text="WlanFullmacImpl_GetIfaceHistogramStats_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=595)*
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

### WlanFullmacImpl_GetIfaceStats_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_GetIfaceStats_Result data-text="WlanFullmacImpl_GetIfaceStats_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=592)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_GetIfaceStats_Result.response">
<td><h3 id="WlanFullmacImpl_GetIfaceStats_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_GetIfaceStats_Response'>WlanFullmacImpl_GetIfaceStats_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_GetIfaceStats_Result.err">
<td><h3 id="WlanFullmacImpl_GetIfaceStats_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_GetScheduledScanEnabled_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_GetScheduledScanEnabled_Result data-text="WlanFullmacImpl_GetScheduledScanEnabled_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=498)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_GetScheduledScanEnabled_Result.response">
<td><h3 id="WlanFullmacImpl_GetScheduledScanEnabled_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_GetScheduledScanEnabled_Response'>WlanFullmacImpl_GetScheduledScanEnabled_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_GetScheduledScanEnabled_Result.err">
<td><h3 id="WlanFullmacImpl_GetScheduledScanEnabled_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_GetScheduledScanEnabled_Result.framework_err">
<td><h3 id="WlanFullmacImpl_GetScheduledScanEnabled_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_GetSignalReport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_GetSignalReport_Result data-text="WlanFullmacImpl_GetSignalReport_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=598)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_GetSignalReport_Result.response">
<td><h3 id="WlanFullmacImpl_GetSignalReport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.stats/'>fuchsia.wlan.stats</a>/<a class='link' href='../fuchsia.wlan.stats/#SignalReport'>SignalReport</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_GetSignalReport_Result.err">
<td><h3 id="WlanFullmacImpl_GetSignalReport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_Init_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanFullmacImpl_Init_Result data-text="WlanFullmacImpl_Init_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=418)*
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

### WlanFullmacImpl_InstallApfPacketFilter_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_InstallApfPacketFilter_Result data-text="WlanFullmacImpl_InstallApfPacketFilter_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=645)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_InstallApfPacketFilter_Result.response">
<td><h3 id="WlanFullmacImpl_InstallApfPacketFilter_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_InstallApfPacketFilter_Response'>WlanFullmacImpl_InstallApfPacketFilter_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_InstallApfPacketFilter_Result.err">
<td><h3 id="WlanFullmacImpl_InstallApfPacketFilter_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_InstallApfPacketFilter_Result.framework_err">
<td><h3 id="WlanFullmacImpl_InstallApfPacketFilter_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_QueryApfPacketFilterSupport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_QueryApfPacketFilterSupport_Result data-text="WlanFullmacImpl_QueryApfPacketFilterSupport_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=450)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_QueryApfPacketFilterSupport_Result.response">
<td><h3 id="WlanFullmacImpl_QueryApfPacketFilterSupport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_QueryApfPacketFilterSupport_Response'>WlanFullmacImpl_QueryApfPacketFilterSupport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_QueryApfPacketFilterSupport_Result.err">
<td><h3 id="WlanFullmacImpl_QueryApfPacketFilterSupport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_QueryApfPacketFilterSupport_Result.framework_err">
<td><h3 id="WlanFullmacImpl_QueryApfPacketFilterSupport_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_QueryRssiMonitorSupport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_QueryRssiMonitorSupport_Result data-text="WlanFullmacImpl_QueryRssiMonitorSupport_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=453)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_QueryRssiMonitorSupport_Result.response">
<td><h3 id="WlanFullmacImpl_QueryRssiMonitorSupport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_QueryRssiMonitorSupport_Response'>WlanFullmacImpl_QueryRssiMonitorSupport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_QueryRssiMonitorSupport_Result.err">
<td><h3 id="WlanFullmacImpl_QueryRssiMonitorSupport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_QueryRssiMonitorSupport_Result.framework_err">
<td><h3 id="WlanFullmacImpl_QueryRssiMonitorSupport_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_QuerySecuritySupport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_QuerySecuritySupport_Result data-text="WlanFullmacImpl_QuerySecuritySupport_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=440)*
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
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=443)*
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

### WlanFullmacImpl_QueryTelemetrySupport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_QueryTelemetrySupport_Result data-text="WlanFullmacImpl_QueryTelemetrySupport_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=446)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_QueryTelemetrySupport_Result.response">
<td><h3 id="WlanFullmacImpl_QueryTelemetrySupport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_QueryTelemetrySupport_Response'>WlanFullmacImpl_QueryTelemetrySupport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_QueryTelemetrySupport_Result.err">
<td><h3 id="WlanFullmacImpl_QueryTelemetrySupport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_Query_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_Query_Result data-text="WlanFullmacImpl_Query_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=426)*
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

### WlanFullmacImpl_ReadApfPacketFilterData_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_ReadApfPacketFilterData_Result data-text="WlanFullmacImpl_ReadApfPacketFilterData_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=654)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_ReadApfPacketFilterData_Result.response">
<td><h3 id="WlanFullmacImpl_ReadApfPacketFilterData_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_ReadApfPacketFilterData_Response'>WlanFullmacImpl_ReadApfPacketFilterData_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_ReadApfPacketFilterData_Result.err">
<td><h3 id="WlanFullmacImpl_ReadApfPacketFilterData_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_ReadApfPacketFilterData_Result.framework_err">
<td><h3 id="WlanFullmacImpl_ReadApfPacketFilterData_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_SetApfPacketFilterEnabled_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_SetApfPacketFilterEnabled_Result data-text="WlanFullmacImpl_SetApfPacketFilterEnabled_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=659)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_SetApfPacketFilterEnabled_Result.response">
<td><h3 id="WlanFullmacImpl_SetApfPacketFilterEnabled_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_SetApfPacketFilterEnabled_Response'>WlanFullmacImpl_SetApfPacketFilterEnabled_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_SetApfPacketFilterEnabled_Result.err">
<td><h3 id="WlanFullmacImpl_SetApfPacketFilterEnabled_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_SetApfPacketFilterEnabled_Result.framework_err">
<td><h3 id="WlanFullmacImpl_SetApfPacketFilterEnabled_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_SetMacAddress_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_SetMacAddress_Result data-text="WlanFullmacImpl_SetMacAddress_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=639)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_SetMacAddress_Result.response">
<td><h3 id="WlanFullmacImpl_SetMacAddress_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_SetMacAddress_Response'>WlanFullmacImpl_SetMacAddress_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_SetMacAddress_Result.err">
<td><h3 id="WlanFullmacImpl_SetMacAddress_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_StartRssiMonitor_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_StartRssiMonitor_Result data-text="WlanFullmacImpl_StartRssiMonitor_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=677)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_StartRssiMonitor_Result.response">
<td><h3 id="WlanFullmacImpl_StartRssiMonitor_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_StartRssiMonitor_Response'>WlanFullmacImpl_StartRssiMonitor_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_StartRssiMonitor_Result.err">
<td><h3 id="WlanFullmacImpl_StartRssiMonitor_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_StartRssiMonitor_Result.framework_err">
<td><h3 id="WlanFullmacImpl_StartRssiMonitor_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_StartScheduledScan_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_StartScheduledScan_Result data-text="WlanFullmacImpl_StartScheduledScan_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=488)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_StartScheduledScan_Result.response">
<td><h3 id="WlanFullmacImpl_StartScheduledScan_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_StartScheduledScan_Response'>WlanFullmacImpl_StartScheduledScan_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_StartScheduledScan_Result.err">
<td><h3 id="WlanFullmacImpl_StartScheduledScan_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_StartScheduledScan_Result.framework_err">
<td><h3 id="WlanFullmacImpl_StartScheduledScan_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_StopRssiMonitor_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_StopRssiMonitor_Result data-text="WlanFullmacImpl_StopRssiMonitor_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=678)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_StopRssiMonitor_Result.response">
<td><h3 id="WlanFullmacImpl_StopRssiMonitor_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_StopRssiMonitor_Response'>WlanFullmacImpl_StopRssiMonitor_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_StopRssiMonitor_Result.err">
<td><h3 id="WlanFullmacImpl_StopRssiMonitor_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_StopRssiMonitor_Result.framework_err">
<td><h3 id="WlanFullmacImpl_StopRssiMonitor_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanFullmacImpl_StopScheduledScan_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanFullmacImpl_StopScheduledScan_Result data-text="WlanFullmacImpl_StopScheduledScan_Result"}
*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=496)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanFullmacImpl_StopScheduledScan_Result.response">
<td><h3 id="WlanFullmacImpl_StopScheduledScan_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanFullmacImpl_StopScheduledScan_Response'>WlanFullmacImpl_StopScheduledScan_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_StopScheduledScan_Result.err">
<td><h3 id="WlanFullmacImpl_StopScheduledScan_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanFullmacImpl_StopScheduledScan_Result.framework_err">
<td><h3 id="WlanFullmacImpl_StopScheduledScan_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="WLAN_MAX_KEYLIST_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=30">WLAN_MAX_KEYLIST_SIZE</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="WLAN_VIE_MAX_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=21">WLAN_VIE_MAX_LEN</a></td>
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

*Defined in [fuchsia.wlan.fullmac/fullmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=681)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="wlan_fullmac_impl">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.fullmac/fullmac.fidl;l=682">wlan_fullmac_impl</a></td>
            <td>
                <code>fuchsia.wlan.fullmac/WlanFullmacImpl</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
