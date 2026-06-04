<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.wlan.softmac

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>


## **PROTOCOLS**

## EthernetRx {#EthernetRx}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=400)*
<p>Protocol for sending an Ethernet frame from the bridged wlansoftmac
driver to the wlansoftmac driver.</p>
<h1>Experimental</h1>
<p>This protocol is implemented as a foreign function interface (FFI)
between the wlansoftmac driver and the bridged driver solely to improve
the performance of processing data frames through the wlan-mlme library.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Transfer {#EthernetRx.Transfer}




#### Request {#EthernetRx.Transfer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#EthernetRxTransferRequest'>EthernetRxTransferRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#EthernetRx.Transfer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#EthernetRx_Transfer_Result'>EthernetRx_Transfer_Result</a></code>
            </td>
        </tr>
</table>

## EthernetTx {#EthernetTx}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=427)*
<p>Protocol for sending an Ethernet frame from the wlansoftmac driver to the bridged
wlansoftmac driver.</p>
<h1>Experimental</h1>
<p>This protocol is implemented as a foreign function interface (FFI)
between the wlansoftmac driver and the bridged driver solely to improve
the performance of processing data frames through the wlan-mlme library.</p>
<h1>Safety</h1>
<p>The <code>complete_borrowed_operation</code> field must be a function pointer of the type
void (<em>)(eth::BorrowedOperation&lt;&gt;</em>, zx_status_t) where the first argument
is the value of <code>borrowed_operation</code> field.</p>
<p>Calling <code>complete_borrowed_operation</code> will result in calling
<code>eth::BorrowedOperation&lt;&gt;::Complete()</code> to release ownership of the packet. This
must be called exactly once. Failing to call <code>complete_borrowed_operation</code>
will leak memory, and calling more than once will result in use-after-free.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Transfer {#EthernetTx.Transfer}




#### Request {#EthernetTx.Transfer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#EthernetTxTransferRequest'>EthernetTxTransferRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#EthernetTx.Transfer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#EthernetTx_Transfer_Result'>EthernetTx_Transfer_Result</a></code>
            </td>
        </tr>
</table>

## WlanRx {#WlanRx}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=446)*
<p>Protocol for sending a WLAN frame from the wlansoftmac driver to the bridged
wlansoftmac driver.</p>
<h1>Experimental</h1>
<p>This protocol is implemented as a foreign function interface (FFI)
between the wlansoftmac driver and the bridged driver solely to improve
the performance of processing data frames through the wlan-mlme library.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Transfer {#WlanRx.Transfer}




#### Request {#WlanRx.Transfer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanRxTransferRequest'>WlanRxTransferRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanRx.Transfer_Response}

&lt;EMPTY&gt;

## WlanSoftmac {#WlanSoftmac}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=974)*
<p><code>WlanSoftmac</code> is an SDK versioned protocol implemented by third-party drivers.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>


### CancelScan {#WlanSoftmac.CancelScan}

<p>Cancels the ongoing scan corresponding to <code>scan_id</code>,
where <code>scan_id</code> is an identifier returned by
<code>StartPassiveScan()</code> or <code>StartActiveScan()</code>. If cancellation succeeds,
the server will soon call WlanSoftmacIfc.ScanComplete() with the same
<code>scan_id</code>.</p>
<p>A device driver indicates support for <code>CancelScan()</code> using
<code>fuchsia.wlan.common/ScanOffloadExtension.scan_cancel_supported</code>.</p>
<p>Common errors include:</p>
<ul>
<li><code>ZX_ERR_NOT_FOUND</code>: <code>scan_id</code> does not match an ongoing scan.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: Server does not support scan cancellation.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.CancelScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseCancelScanRequest'>WlanSoftmacBaseCancelScanRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmac.CancelScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_CancelScan_Result'>WlanSoftmacBase_CancelScan_Result</a></code>
            </td>
        </tr>
</table>

### ClearAssociation {#WlanSoftmac.ClearAssociation}

<p>Notifies MAC and PHY that the peer has been de-associated.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.ClearAssociation_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseClearAssociationRequest'>WlanSoftmacBaseClearAssociationRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmac.ClearAssociation_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_ClearAssociation_Result'>WlanSoftmacBase_ClearAssociation_Result</a></code>
            </td>
        </tr>
</table>

### DisableBeaconing {#WlanSoftmac.DisableBeaconing}

<p>Disables hardware beaconing.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.DisableBeaconing_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmac.DisableBeaconing_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_DisableBeaconing_Result'>WlanSoftmacBase_DisableBeaconing_Result</a></code>
            </td>
        </tr>
</table>

### EnableBeaconing {#WlanSoftmac.EnableBeaconing}

<p>Enables hardware Beaconing.</p>
<p>This method cannot be called while beaconing is enabled and so
<code>DisableBeaconing</code> must be called prior to this method if beaconing is
enabled.</p>
<p>All request fields are required.</p>
<p>Common errors include:</p>
<ul>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The device does not support hardware beacons.</li>
<li><code>ZX_ERR_INVALID_ARGS</code>: The device cannot transmit the requested
beacon.</li>
<li><code>ZX_ERR_BAD_STATE</code>: The device is already beaconing.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.EnableBeaconing_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseEnableBeaconingRequest'>WlanSoftmacBaseEnableBeaconingRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmac.EnableBeaconing_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_EnableBeaconing_Result'>WlanSoftmacBase_EnableBeaconing_Result</a></code>
            </td>
        </tr>
</table>

### InstallKey {#WlanSoftmac.InstallKey}

<p>Install a key for encryption when transmitting or receiving protected
frames.</p>
<p>Common errors include:
ZX_ERR_INVALID_ARGS: The given config does not specify a valid key.
ZX_ERR_NOT_SUPPORTED: The device does not support the given cipher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.InstallKey_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanKeyConfiguration'>WlanKeyConfiguration</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmac.InstallKey_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_InstallKey_Result'>WlanSoftmacBase_InstallKey_Result</a></code>
            </td>
        </tr>
</table>

### JoinBss {#WlanSoftmac.JoinBss}

<p>Join a specific BSS in which we will participate.
This applies regardless of if we are hosting the BSS or joining it
(indicated by the <code>remote</code> flag in <code>JoinBssRequest</code>).
If successful, the device will switch to the correct channel and perform
any internal filtering/timing operations required to join the BSS.
For client STAs, this is the first step before authenticating.</p>
<p>Common errors include: <br />
ZX_ERR_NOT_SUPPORTED: The device does not support the given bss config.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.JoinBss_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>join_request</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.driver/'>fuchsia.wlan.driver</a>/<a class='link' href='../fuchsia.wlan.driver/#JoinBssRequest'>JoinBssRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmac.JoinBss_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_JoinBss_Result'>WlanSoftmacBase_JoinBss_Result</a></code>
            </td>
        </tr>
</table>

### NotifyAssociationComplete {#WlanSoftmac.NotifyAssociationComplete}

<p>Notifies the device of a successful association and configures
additional parameters necessary to participate in that association.</p>
<h1>Errors</h1>
<p>Common errors include:</p>
<ul>
<li><code>ZX_ERR_BAD_STATE</code>: The device was not previously informed of this BSS
via <code>WlanSoftmac.JoinBss</code>.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.NotifyAssociationComplete_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>assoc_cfg</code></td>
            <td>
                <code><a class='link' href='#WlanAssociationConfig'>WlanAssociationConfig</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmac.NotifyAssociationComplete_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_NotifyAssociationComplete_Result'>WlanSoftmacBase_NotifyAssociationComplete_Result</a></code>
            </td>
        </tr>
</table>

### Query {#WlanSoftmac.Query}

<p>Gets general information about the device and its supported features.
This method is safe to call even when the SoftMAC has not yet started.</p>
<p>Note: The implementation of this method must not depend on a response
from an ethernet driver, otherwise there is a risk of deadlock.
The wlansoftmac driver calls this method synchronously while
serving the fuchsia.hardware.ethernet/EthernetImpl.Query method.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.Query_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmac.Query_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_Query_Result'>WlanSoftmacBase_Query_Result</a></code>
            </td>
        </tr>
</table>

### QueryDiscoverySupport {#WlanSoftmac.QueryDiscoverySupport}

<p>Gets information about the station discovery (e.g., scanning and
probing) features supported by the device. This method is safe to call
even when the SoftMAC has not yet started.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.QueryDiscoverySupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmac.QueryDiscoverySupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QueryDiscoverySupport_Result'>WlanSoftmacBase_QueryDiscoverySupport_Result</a></code>
            </td>
        </tr>
</table>

### QueryMacSublayerSupport {#WlanSoftmac.QueryMacSublayerSupport}

<p>Gets information about the MAC features supported by the device. This
method is safe to call even when the SoftMAC has not yet started.</p>
<p>Note: The implementation of this method must not depend on a response
from an ethernet driver, otherwise there is a risk of deadlock.
The wlansoftmac driver calls this method synchronously while
serving the fuchsia.hardware.ethernet/EthernetImpl.Query method.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.QueryMacSublayerSupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmac.QueryMacSublayerSupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QueryMacSublayerSupport_Result'>WlanSoftmacBase_QueryMacSublayerSupport_Result</a></code>
            </td>
        </tr>
</table>

### QuerySecuritySupport {#WlanSoftmac.QuerySecuritySupport}

<p>Gets information about the security features supported by the device.
This method is safe to call even when the SoftMAC has not yet started.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.QuerySecuritySupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmac.QuerySecuritySupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QuerySecuritySupport_Result'>WlanSoftmacBase_QuerySecuritySupport_Result</a></code>
            </td>
        </tr>
</table>

### QuerySpectrumManagementSupport {#WlanSoftmac.QuerySpectrumManagementSupport}

<p>Gets information about the spectrum usage (e.g., DFS) features supported
by the device. This method is safe to call even when the SoftMAC has not
yet started.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.QuerySpectrumManagementSupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmac.QuerySpectrumManagementSupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QuerySpectrumManagementSupport_Result'>WlanSoftmacBase_QuerySpectrumManagementSupport_Result</a></code>
            </td>
        </tr>
</table>

### QueueTx {#WlanSoftmac.QueueTx}

<p>Queue a packet for transmission. May return before a packet has actually
been transmitted. This call does not take ownership of the buffer passed in
the WlanTxPacket.</p>
<p>Errors result from a failure to queue the packet for transmission.
An OK result thus only indicates that the packet was queued, <em>not</em> that
it was successfully transmitted.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>



#### Request {#WlanSoftmac.QueueTx_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>packet</code></td>
            <td>
                <code><a class='link' href='#WlanTxPacket'>WlanTxPacket</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmac.QueueTx_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmac_QueueTx_Result'>WlanSoftmac_QueueTx_Result</a></code>
            </td>
        </tr>
</table>

### SetChannel {#WlanSoftmac.SetChannel}

<p>Set the primary radio channel, e.g. in response to a channel switch event.
If successful, this will trigger the channel switch immediately. This may
impact the transmission of any frames that are in-flight, and might also
interfere with an ongoing scan request.</p>
<p>Common errors include: <br />
ZX_ERR_NOT_SUPPORTED: The device cannot switch to the requested channel.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.SetChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseSetChannelRequest'>WlanSoftmacBaseSetChannelRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmac.SetChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_SetChannel_Result'>WlanSoftmacBase_SetChannel_Result</a></code>
            </td>
        </tr>
</table>

### Start {#WlanSoftmac.Start}

<p>Signal to the server that the MLME for the iface is ready to send and receive
frames.</p>
<p>The client provides the following arguments:</p>
<ul>
<li><code>ifc</code>: The client end of a <code>WlanSoftmaIfc</code> server which the
server will use to send events to the client.</li>
</ul>
<p>The server returns a server end of a <code>fuchsia.wlan.mlme/MLME</code> protocol. The SME
for the iface owns the client end. Thus, this channel is used for SME &lt;-&gt; MLME
communication.</p>
<p>Except where noted, <code>WlanSoftmac</code> methods must only be called after
a successful call to <code>WlanSoftmac.Start</code>.</p>
<p>Common errors include:</p>
<ul>
<li><code>ZX_ERR_ALREADY_BOUND</code>: <code>Start</code> was already called on this softmac.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>



#### Request {#WlanSoftmac.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ifc</code></td>
            <td>
                <code>client_end:<a class='link' href='#WlanSoftmacIfc'>WlanSoftmacIfc</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmac.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmac_Start_Result'>WlanSoftmac_Start_Result</a></code>
            </td>
        </tr>
</table>

### StartActiveScan {#WlanSoftmac.StartActiveScan}

<p>Starts an active scan. The server will deliver scan results
as Beacon or Probe Response frames using WlanSoftmacIfc.Recv().
When complete, the server will call WlanSoftmacIfc.ScanComplete()
with the same <code>scan_id</code> returned by StartActiveScan().</p>
<p>A device driver indicates support for <code>StartActiveScan()</code> using
<code>fuchsia.wlan.common/ProbeRequestOffloadExtension.supported</code>.</p>
<p>Common errors include:
ZX_ERR_INVALID_ARGS: The device is not capable of performing the
requested scan, e.g. because an incompatible channel was requested.
ZX_ERR_UNAVAILABLE: The device cannot currently perform scans.
ZX_ERR_SHOULD_WAIT: Another scan is already in-progress.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.StartActiveScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacStartActiveScanRequest'>WlanSoftmacStartActiveScanRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmac.StartActiveScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_StartActiveScan_Result'>WlanSoftmacBase_StartActiveScan_Result</a></code>
            </td>
        </tr>
</table>

### StartPassiveScan {#WlanSoftmac.StartPassiveScan}

<p>Starts a passive scan. The server will deliver scan results
as Beacon frames using WlanSoftmacIfc.Recv(). When complete,
the server will call WlanSoftmacIfc.ScanComplete() with the
same <code>scan_id</code> returned by StartPassiveScan().</p>
<p>The server indicates support for <code>StartPassiveScan()</code> using
<code>fuchsia.wlan.common/ScanOffloadExtension.supported</code>.</p>
<p>Common errors include:
ZX_ERR_INVALID_ARGS: The device is not capable of performing the
requested scan, e.g. because an incompatible channel was requested.
ZX_ERR_UNAVAILABLE: The device cannot currently perform scans.
ZX_ERR_SHOULD_WAIT: Another scan is already in-progress.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.StartPassiveScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseStartPassiveScanRequest'>WlanSoftmacBaseStartPassiveScanRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmac.StartPassiveScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_StartPassiveScan_Result'>WlanSoftmacBase_StartPassiveScan_Result</a></code>
            </td>
        </tr>
</table>

### Stop {#WlanSoftmac.Stop}

<p>Shut down the softmac if it is running.
Safe to call when the softmac is not running.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>



#### Request {#WlanSoftmac.Stop_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmac.Stop_Response}

&lt;EMPTY&gt;

### UpdateWmmParameters {#WlanSoftmac.UpdateWmmParameters}

<p>Indicate the device of modified WiFi Multimedia (WMM) parameters for a
particular access category (AC).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmac.UpdateWmmParameters_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseUpdateWmmParametersRequest'>WlanSoftmacBaseUpdateWmmParametersRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmac.UpdateWmmParameters_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_UpdateWmmParameters_Result'>WlanSoftmacBase_UpdateWmmParameters_Result</a></code>
            </td>
        </tr>
</table>

## WlanSoftmacBase {#WlanSoftmacBase}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=636)*
<p><code>WlanSoftmacBase</code> is a template protocol intended to be composed into
<code>WlanSoftmacBridge</code> and <code>WlanSoftmac</code>. <code>WlanSoftmacBase</code> contains all method
that both <code>WlanSoftmacBridge</code> and <code>WlanSoftmac</code> have in common.
<code>WlanSoftmacBase</code> should not be implemented directly.</p>
<p>NOTE: All methods use a <code>selector</code> attribute to maintain their ordinal
following migration from <code>WlanSoftmac</code> into this protocol. This is necessary
to preserve API compatibility.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### CancelScan {#WlanSoftmacBase.CancelScan}

<p>Cancels the ongoing scan corresponding to <code>scan_id</code>,
where <code>scan_id</code> is an identifier returned by
<code>StartPassiveScan()</code> or <code>StartActiveScan()</code>. If cancellation succeeds,
the server will soon call WlanSoftmacIfc.ScanComplete() with the same
<code>scan_id</code>.</p>
<p>A device driver indicates support for <code>CancelScan()</code> using
<code>fuchsia.wlan.common/ScanOffloadExtension.scan_cancel_supported</code>.</p>
<p>Common errors include:</p>
<ul>
<li><code>ZX_ERR_NOT_FOUND</code>: <code>scan_id</code> does not match an ongoing scan.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: Server does not support scan cancellation.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.CancelScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseCancelScanRequest'>WlanSoftmacBaseCancelScanRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBase.CancelScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_CancelScan_Result'>WlanSoftmacBase_CancelScan_Result</a></code>
            </td>
        </tr>
</table>

### ClearAssociation {#WlanSoftmacBase.ClearAssociation}

<p>Notifies MAC and PHY that the peer has been de-associated.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.ClearAssociation_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseClearAssociationRequest'>WlanSoftmacBaseClearAssociationRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBase.ClearAssociation_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_ClearAssociation_Result'>WlanSoftmacBase_ClearAssociation_Result</a></code>
            </td>
        </tr>
</table>

### DisableBeaconing {#WlanSoftmacBase.DisableBeaconing}

<p>Disables hardware beaconing.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.DisableBeaconing_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacBase.DisableBeaconing_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_DisableBeaconing_Result'>WlanSoftmacBase_DisableBeaconing_Result</a></code>
            </td>
        </tr>
</table>

### EnableBeaconing {#WlanSoftmacBase.EnableBeaconing}

<p>Enables hardware Beaconing.</p>
<p>This method cannot be called while beaconing is enabled and so
<code>DisableBeaconing</code> must be called prior to this method if beaconing is
enabled.</p>
<p>All request fields are required.</p>
<p>Common errors include:</p>
<ul>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The device does not support hardware beacons.</li>
<li><code>ZX_ERR_INVALID_ARGS</code>: The device cannot transmit the requested
beacon.</li>
<li><code>ZX_ERR_BAD_STATE</code>: The device is already beaconing.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.EnableBeaconing_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseEnableBeaconingRequest'>WlanSoftmacBaseEnableBeaconingRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBase.EnableBeaconing_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_EnableBeaconing_Result'>WlanSoftmacBase_EnableBeaconing_Result</a></code>
            </td>
        </tr>
</table>

### InstallKey {#WlanSoftmacBase.InstallKey}

<p>Install a key for encryption when transmitting or receiving protected
frames.</p>
<p>Common errors include:
ZX_ERR_INVALID_ARGS: The given config does not specify a valid key.
ZX_ERR_NOT_SUPPORTED: The device does not support the given cipher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.InstallKey_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanKeyConfiguration'>WlanKeyConfiguration</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBase.InstallKey_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_InstallKey_Result'>WlanSoftmacBase_InstallKey_Result</a></code>
            </td>
        </tr>
</table>

### JoinBss {#WlanSoftmacBase.JoinBss}

<p>Join a specific BSS in which we will participate.
This applies regardless of if we are hosting the BSS or joining it
(indicated by the <code>remote</code> flag in <code>JoinBssRequest</code>).
If successful, the device will switch to the correct channel and perform
any internal filtering/timing operations required to join the BSS.
For client STAs, this is the first step before authenticating.</p>
<p>Common errors include: <br />
ZX_ERR_NOT_SUPPORTED: The device does not support the given bss config.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.JoinBss_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>join_request</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.driver/'>fuchsia.wlan.driver</a>/<a class='link' href='../fuchsia.wlan.driver/#JoinBssRequest'>JoinBssRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBase.JoinBss_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_JoinBss_Result'>WlanSoftmacBase_JoinBss_Result</a></code>
            </td>
        </tr>
</table>

### NotifyAssociationComplete {#WlanSoftmacBase.NotifyAssociationComplete}

<p>Notifies the device of a successful association and configures
additional parameters necessary to participate in that association.</p>
<h1>Errors</h1>
<p>Common errors include:</p>
<ul>
<li><code>ZX_ERR_BAD_STATE</code>: The device was not previously informed of this BSS
via <code>WlanSoftmac.JoinBss</code>.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.NotifyAssociationComplete_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>assoc_cfg</code></td>
            <td>
                <code><a class='link' href='#WlanAssociationConfig'>WlanAssociationConfig</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBase.NotifyAssociationComplete_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_NotifyAssociationComplete_Result'>WlanSoftmacBase_NotifyAssociationComplete_Result</a></code>
            </td>
        </tr>
</table>

### Query {#WlanSoftmacBase.Query}

<p>Gets general information about the device and its supported features.
This method is safe to call even when the SoftMAC has not yet started.</p>
<p>Note: The implementation of this method must not depend on a response
from an ethernet driver, otherwise there is a risk of deadlock.
The wlansoftmac driver calls this method synchronously while
serving the fuchsia.hardware.ethernet/EthernetImpl.Query method.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.Query_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacBase.Query_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_Query_Result'>WlanSoftmacBase_Query_Result</a></code>
            </td>
        </tr>
</table>

### QueryDiscoverySupport {#WlanSoftmacBase.QueryDiscoverySupport}

<p>Gets information about the station discovery (e.g., scanning and
probing) features supported by the device. This method is safe to call
even when the SoftMAC has not yet started.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.QueryDiscoverySupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacBase.QueryDiscoverySupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QueryDiscoverySupport_Result'>WlanSoftmacBase_QueryDiscoverySupport_Result</a></code>
            </td>
        </tr>
</table>

### QueryMacSublayerSupport {#WlanSoftmacBase.QueryMacSublayerSupport}

<p>Gets information about the MAC features supported by the device. This
method is safe to call even when the SoftMAC has not yet started.</p>
<p>Note: The implementation of this method must not depend on a response
from an ethernet driver, otherwise there is a risk of deadlock.
The wlansoftmac driver calls this method synchronously while
serving the fuchsia.hardware.ethernet/EthernetImpl.Query method.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.QueryMacSublayerSupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacBase.QueryMacSublayerSupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QueryMacSublayerSupport_Result'>WlanSoftmacBase_QueryMacSublayerSupport_Result</a></code>
            </td>
        </tr>
</table>

### QuerySecuritySupport {#WlanSoftmacBase.QuerySecuritySupport}

<p>Gets information about the security features supported by the device.
This method is safe to call even when the SoftMAC has not yet started.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.QuerySecuritySupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacBase.QuerySecuritySupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QuerySecuritySupport_Result'>WlanSoftmacBase_QuerySecuritySupport_Result</a></code>
            </td>
        </tr>
</table>

### QuerySpectrumManagementSupport {#WlanSoftmacBase.QuerySpectrumManagementSupport}

<p>Gets information about the spectrum usage (e.g., DFS) features supported
by the device. This method is safe to call even when the SoftMAC has not
yet started.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.QuerySpectrumManagementSupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacBase.QuerySpectrumManagementSupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QuerySpectrumManagementSupport_Result'>WlanSoftmacBase_QuerySpectrumManagementSupport_Result</a></code>
            </td>
        </tr>
</table>

### SetChannel {#WlanSoftmacBase.SetChannel}

<p>Set the primary radio channel, e.g. in response to a channel switch event.
If successful, this will trigger the channel switch immediately. This may
impact the transmission of any frames that are in-flight, and might also
interfere with an ongoing scan request.</p>
<p>Common errors include: <br />
ZX_ERR_NOT_SUPPORTED: The device cannot switch to the requested channel.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.SetChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseSetChannelRequest'>WlanSoftmacBaseSetChannelRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBase.SetChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_SetChannel_Result'>WlanSoftmacBase_SetChannel_Result</a></code>
            </td>
        </tr>
</table>

### StartActiveScan {#WlanSoftmacBase.StartActiveScan}

<p>Starts an active scan. The server will deliver scan results
as Beacon or Probe Response frames using WlanSoftmacIfc.Recv().
When complete, the server will call WlanSoftmacIfc.ScanComplete()
with the same <code>scan_id</code> returned by StartActiveScan().</p>
<p>A device driver indicates support for <code>StartActiveScan()</code> using
<code>fuchsia.wlan.common/ProbeRequestOffloadExtension.supported</code>.</p>
<p>Common errors include:
ZX_ERR_INVALID_ARGS: The device is not capable of performing the
requested scan, e.g. because an incompatible channel was requested.
ZX_ERR_UNAVAILABLE: The device cannot currently perform scans.
ZX_ERR_SHOULD_WAIT: Another scan is already in-progress.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.StartActiveScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacStartActiveScanRequest'>WlanSoftmacStartActiveScanRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBase.StartActiveScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_StartActiveScan_Result'>WlanSoftmacBase_StartActiveScan_Result</a></code>
            </td>
        </tr>
</table>

### StartPassiveScan {#WlanSoftmacBase.StartPassiveScan}

<p>Starts a passive scan. The server will deliver scan results
as Beacon frames using WlanSoftmacIfc.Recv(). When complete,
the server will call WlanSoftmacIfc.ScanComplete() with the
same <code>scan_id</code> returned by StartPassiveScan().</p>
<p>The server indicates support for <code>StartPassiveScan()</code> using
<code>fuchsia.wlan.common/ScanOffloadExtension.supported</code>.</p>
<p>Common errors include:
ZX_ERR_INVALID_ARGS: The device is not capable of performing the
requested scan, e.g. because an incompatible channel was requested.
ZX_ERR_UNAVAILABLE: The device cannot currently perform scans.
ZX_ERR_SHOULD_WAIT: Another scan is already in-progress.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.StartPassiveScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseStartPassiveScanRequest'>WlanSoftmacBaseStartPassiveScanRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBase.StartPassiveScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_StartPassiveScan_Result'>WlanSoftmacBase_StartPassiveScan_Result</a></code>
            </td>
        </tr>
</table>

### UpdateWmmParameters {#WlanSoftmacBase.UpdateWmmParameters}

<p>Indicate the device of modified WiFi Multimedia (WMM) parameters for a
particular access category (AC).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBase.UpdateWmmParameters_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseUpdateWmmParametersRequest'>WlanSoftmacBaseUpdateWmmParametersRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBase.UpdateWmmParameters_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_UpdateWmmParameters_Result'>WlanSoftmacBase_UpdateWmmParameters_Result</a></code>
            </td>
        </tr>
</table>

## WlanSoftmacBridge {#WlanSoftmacBridge}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=881)*
<p><code>WlanSoftmacBridge</code> is the protocol the <code>wlansoftmac</code> driver serves
to the bridged driver. This protocol <strong>should not</strong> be implemented
by a vendor driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>


### CancelScan {#WlanSoftmacBridge.CancelScan}

<p>Cancels the ongoing scan corresponding to <code>scan_id</code>,
where <code>scan_id</code> is an identifier returned by
<code>StartPassiveScan()</code> or <code>StartActiveScan()</code>. If cancellation succeeds,
the server will soon call WlanSoftmacIfc.ScanComplete() with the same
<code>scan_id</code>.</p>
<p>A device driver indicates support for <code>CancelScan()</code> using
<code>fuchsia.wlan.common/ScanOffloadExtension.scan_cancel_supported</code>.</p>
<p>Common errors include:</p>
<ul>
<li><code>ZX_ERR_NOT_FOUND</code>: <code>scan_id</code> does not match an ongoing scan.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: Server does not support scan cancellation.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.CancelScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseCancelScanRequest'>WlanSoftmacBaseCancelScanRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBridge.CancelScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_CancelScan_Result'>WlanSoftmacBase_CancelScan_Result</a></code>
            </td>
        </tr>
</table>

### ClearAssociation {#WlanSoftmacBridge.ClearAssociation}

<p>Notifies MAC and PHY that the peer has been de-associated.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.ClearAssociation_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseClearAssociationRequest'>WlanSoftmacBaseClearAssociationRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBridge.ClearAssociation_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_ClearAssociation_Result'>WlanSoftmacBase_ClearAssociation_Result</a></code>
            </td>
        </tr>
</table>

### DisableBeaconing {#WlanSoftmacBridge.DisableBeaconing}

<p>Disables hardware beaconing.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.DisableBeaconing_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacBridge.DisableBeaconing_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_DisableBeaconing_Result'>WlanSoftmacBase_DisableBeaconing_Result</a></code>
            </td>
        </tr>
</table>

### EnableBeaconing {#WlanSoftmacBridge.EnableBeaconing}

<p>Enables hardware Beaconing.</p>
<p>This method cannot be called while beaconing is enabled and so
<code>DisableBeaconing</code> must be called prior to this method if beaconing is
enabled.</p>
<p>All request fields are required.</p>
<p>Common errors include:</p>
<ul>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The device does not support hardware beacons.</li>
<li><code>ZX_ERR_INVALID_ARGS</code>: The device cannot transmit the requested
beacon.</li>
<li><code>ZX_ERR_BAD_STATE</code>: The device is already beaconing.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.EnableBeaconing_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseEnableBeaconingRequest'>WlanSoftmacBaseEnableBeaconingRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBridge.EnableBeaconing_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_EnableBeaconing_Result'>WlanSoftmacBase_EnableBeaconing_Result</a></code>
            </td>
        </tr>
</table>

### InstallKey {#WlanSoftmacBridge.InstallKey}

<p>Install a key for encryption when transmitting or receiving protected
frames.</p>
<p>Common errors include:
ZX_ERR_INVALID_ARGS: The given config does not specify a valid key.
ZX_ERR_NOT_SUPPORTED: The device does not support the given cipher.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.InstallKey_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanKeyConfiguration'>WlanKeyConfiguration</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBridge.InstallKey_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_InstallKey_Result'>WlanSoftmacBase_InstallKey_Result</a></code>
            </td>
        </tr>
</table>

### JoinBss {#WlanSoftmacBridge.JoinBss}

<p>Join a specific BSS in which we will participate.
This applies regardless of if we are hosting the BSS or joining it
(indicated by the <code>remote</code> flag in <code>JoinBssRequest</code>).
If successful, the device will switch to the correct channel and perform
any internal filtering/timing operations required to join the BSS.
For client STAs, this is the first step before authenticating.</p>
<p>Common errors include: <br />
ZX_ERR_NOT_SUPPORTED: The device does not support the given bss config.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.JoinBss_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>join_request</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.driver/'>fuchsia.wlan.driver</a>/<a class='link' href='../fuchsia.wlan.driver/#JoinBssRequest'>JoinBssRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBridge.JoinBss_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_JoinBss_Result'>WlanSoftmacBase_JoinBss_Result</a></code>
            </td>
        </tr>
</table>

### NotifyAssociationComplete {#WlanSoftmacBridge.NotifyAssociationComplete}

<p>Notifies the device of a successful association and configures
additional parameters necessary to participate in that association.</p>
<h1>Errors</h1>
<p>Common errors include:</p>
<ul>
<li><code>ZX_ERR_BAD_STATE</code>: The device was not previously informed of this BSS
via <code>WlanSoftmac.JoinBss</code>.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.NotifyAssociationComplete_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>assoc_cfg</code></td>
            <td>
                <code><a class='link' href='#WlanAssociationConfig'>WlanAssociationConfig</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBridge.NotifyAssociationComplete_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_NotifyAssociationComplete_Result'>WlanSoftmacBase_NotifyAssociationComplete_Result</a></code>
            </td>
        </tr>
</table>

### Query {#WlanSoftmacBridge.Query}

<p>Gets general information about the device and its supported features.
This method is safe to call even when the SoftMAC has not yet started.</p>
<p>Note: The implementation of this method must not depend on a response
from an ethernet driver, otherwise there is a risk of deadlock.
The wlansoftmac driver calls this method synchronously while
serving the fuchsia.hardware.ethernet/EthernetImpl.Query method.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.Query_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacBridge.Query_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_Query_Result'>WlanSoftmacBase_Query_Result</a></code>
            </td>
        </tr>
</table>

### QueryDiscoverySupport {#WlanSoftmacBridge.QueryDiscoverySupport}

<p>Gets information about the station discovery (e.g., scanning and
probing) features supported by the device. This method is safe to call
even when the SoftMAC has not yet started.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.QueryDiscoverySupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacBridge.QueryDiscoverySupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QueryDiscoverySupport_Result'>WlanSoftmacBase_QueryDiscoverySupport_Result</a></code>
            </td>
        </tr>
</table>

### QueryMacSublayerSupport {#WlanSoftmacBridge.QueryMacSublayerSupport}

<p>Gets information about the MAC features supported by the device. This
method is safe to call even when the SoftMAC has not yet started.</p>
<p>Note: The implementation of this method must not depend on a response
from an ethernet driver, otherwise there is a risk of deadlock.
The wlansoftmac driver calls this method synchronously while
serving the fuchsia.hardware.ethernet/EthernetImpl.Query method.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.QueryMacSublayerSupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacBridge.QueryMacSublayerSupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QueryMacSublayerSupport_Result'>WlanSoftmacBase_QueryMacSublayerSupport_Result</a></code>
            </td>
        </tr>
</table>

### QuerySecuritySupport {#WlanSoftmacBridge.QuerySecuritySupport}

<p>Gets information about the security features supported by the device.
This method is safe to call even when the SoftMAC has not yet started.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.QuerySecuritySupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacBridge.QuerySecuritySupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QuerySecuritySupport_Result'>WlanSoftmacBase_QuerySecuritySupport_Result</a></code>
            </td>
        </tr>
</table>

### QuerySpectrumManagementSupport {#WlanSoftmacBridge.QuerySpectrumManagementSupport}

<p>Gets information about the spectrum usage (e.g., DFS) features supported
by the device. This method is safe to call even when the SoftMAC has not
yet started.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.QuerySpectrumManagementSupport_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacBridge.QuerySpectrumManagementSupport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QuerySpectrumManagementSupport_Result'>WlanSoftmacBase_QuerySpectrumManagementSupport_Result</a></code>
            </td>
        </tr>
</table>

### SetChannel {#WlanSoftmacBridge.SetChannel}

<p>Set the primary radio channel, e.g. in response to a channel switch event.
If successful, this will trigger the channel switch immediately. This may
impact the transmission of any frames that are in-flight, and might also
interfere with an ongoing scan request.</p>
<p>Common errors include: <br />
ZX_ERR_NOT_SUPPORTED: The device cannot switch to the requested channel.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.SetChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseSetChannelRequest'>WlanSoftmacBaseSetChannelRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBridge.SetChannel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_SetChannel_Result'>WlanSoftmacBase_SetChannel_Result</a></code>
            </td>
        </tr>
</table>

### SetEthernetStatus {#WlanSoftmacBridge.SetEthernetStatus}

<p>Forwards a status containing <code>ETHERNET_STATUS_&#42;</code> flags to the
<code>fuchsia.hardware.ethernet/EthernetImplIfc</code> proxy owned by
the C++ portion of wlansoftmac.</p>
<p>As documented, the value of <code>status</code> is set by bits defined in
<code>ETHERNET_STATUS_&#42;</code> flags. However, there is only one flag named
<code>ETHERNET_STATUS_ONLINE</code> and no specification of for the meaning
of specifying no flags. In practice, <code>0x1</code> means the status is up,
and <code>0x0</code> means the status is down.</p>
<p>While this method should belong in something like an
&quot;<code>EthernetImplIfcBridge</code> protocol&quot;, it's included in the
<code>WlanSoftmacBridge</code> protocol as a convenience. The wlansoftmac driver
will eventually cease using a <code>fuchsia.hardware.ethernet/EthernetImplIfc</code>
proxy and use a <code>fuchsia.hardware.network.driver/NetworkDeviceIfc</code>
proxy instead. At that time, an equivalent of this method should be
refactored into a separate bridge.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.SetEthernetStatus_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBridge.SetEthernetStatus_Response}

&lt;EMPTY&gt;

### Start {#WlanSoftmacBridge.Start}

<p>Signal to the server that the MLME for the iface is ready to send and receive
frames.</p>
<p>The client provides the following arguments:</p>
<ul>
<li><code>ifc_bridge</code>: The client end of a <code>WlanSoftmacIfcBridge</code> server which the
<code>wlansoftmac</code> driver will use to forward <code>WlanSoftmacIfc</code> events to
the bridged driver.</li>
<li><code>ethernet_tx</code>: A <code>ethernet_tx_t&#42;</code> casted to a <code>uint64</code>. The
<code>ethernet_tx_t</code> is defined in
<code>//src/connectivity/wlan/drivers/wlansoftmac/rust_driver/c-binding/bindings.h</code>.</li>
<li><code>wlan_rx</code>: A <code>wlan_rx_t&#42;</code> casted to a <code>uint64</code>. The
<code>wlan_rx_t</code> is defined in
<code>//src/connectivity/wlan/drivers/wlansoftmac/rust_driver/c-binding/bindings.h</code>.</li>
</ul>
<p>The server must copy the contents of <code>ethernet_tx_t</code> and <code>wlan_rx_t</code> before
returning from this method. The lifetimes of <code>ethernet_tx_t&#42;</code> and <code>wlan_rx_t&#42;</code> are only as
long as this method call, but the contents of <code>ethernet_tx_t</code> and <code>wlan_rx_t</code> will
live until the server stops the MLME.</p>
<p>The server returns a server end of a <code>fuchsia.wlan.mlme/MLME</code> protocol. The SME
for the iface owns the client end. Thus, this channel is used for SME &lt;-&gt; MLME
communication.</p>
<p>The <code>WlanSoftmacBridge.Start</code> method is different from <code>WlanSoftmac.Start</code>
for two reasons. First, Rust bindings do not exist for Driver transported
protocols, so <code>WlanSoftmacIfcBridge</code> protocol must be Zircon transported to be
usable by the bridged driver. Second, the Zircon transport adds
significant latency compared to the Driver transport. As a result, the
<code>ethernet_tx</code> and <code>wlan_rx</code> arguments provide an FFI for the wlansoftmac driver
to send Ethernet and receive WLAN packets to the bridged driver with
latency comparable or better than a Driver transported protocol.</p>
<p>Except where noted, <code>WlanSoftmacBridge</code> methods must only be called after
a successful call to <code>WlanSoftmacBridge.Start</code>.</p>
<p>Common errors include:</p>
<ul>
<li><code>ZX_ERR_ALREADY_BOUND</code>: <code>Start</code> was already called on this softmac.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ifc_bridge</code></td>
            <td>
                <code>client_end:<a class='link' href='#WlanSoftmacIfcBridge'>WlanSoftmacIfcBridge</a></code>
            </td>
        </tr>
        <tr>
            <td><code>ethernet_tx</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>wlan_rx</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBridge.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBridge_Start_Result'>WlanSoftmacBridge_Start_Result</a></code>
            </td>
        </tr>
</table>

### StartActiveScan {#WlanSoftmacBridge.StartActiveScan}

<p>Starts an active scan. The server will deliver scan results
as Beacon or Probe Response frames using WlanSoftmacIfc.Recv().
When complete, the server will call WlanSoftmacIfc.ScanComplete()
with the same <code>scan_id</code> returned by StartActiveScan().</p>
<p>A device driver indicates support for <code>StartActiveScan()</code> using
<code>fuchsia.wlan.common/ProbeRequestOffloadExtension.supported</code>.</p>
<p>Common errors include:
ZX_ERR_INVALID_ARGS: The device is not capable of performing the
requested scan, e.g. because an incompatible channel was requested.
ZX_ERR_UNAVAILABLE: The device cannot currently perform scans.
ZX_ERR_SHOULD_WAIT: Another scan is already in-progress.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.StartActiveScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacStartActiveScanRequest'>WlanSoftmacStartActiveScanRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBridge.StartActiveScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_StartActiveScan_Result'>WlanSoftmacBase_StartActiveScan_Result</a></code>
            </td>
        </tr>
</table>

### StartPassiveScan {#WlanSoftmacBridge.StartPassiveScan}

<p>Starts a passive scan. The server will deliver scan results
as Beacon frames using WlanSoftmacIfc.Recv(). When complete,
the server will call WlanSoftmacIfc.ScanComplete() with the
same <code>scan_id</code> returned by StartPassiveScan().</p>
<p>The server indicates support for <code>StartPassiveScan()</code> using
<code>fuchsia.wlan.common/ScanOffloadExtension.supported</code>.</p>
<p>Common errors include:
ZX_ERR_INVALID_ARGS: The device is not capable of performing the
requested scan, e.g. because an incompatible channel was requested.
ZX_ERR_UNAVAILABLE: The device cannot currently perform scans.
ZX_ERR_SHOULD_WAIT: Another scan is already in-progress.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.StartPassiveScan_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseStartPassiveScanRequest'>WlanSoftmacBaseStartPassiveScanRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBridge.StartPassiveScan_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_StartPassiveScan_Result'>WlanSoftmacBase_StartPassiveScan_Result</a></code>
            </td>
        </tr>
</table>

### UpdateWmmParameters {#WlanSoftmacBridge.UpdateWmmParameters}

<p>Indicate the device of modified WiFi Multimedia (WMM) parameters for a
particular access category (AC).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacBridge.UpdateWmmParameters_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBaseUpdateWmmParametersRequest'>WlanSoftmacBaseUpdateWmmParametersRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacBridge.UpdateWmmParameters_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_UpdateWmmParameters_Result'>WlanSoftmacBase_UpdateWmmParameters_Result</a></code>
            </td>
        </tr>
</table>

## WlanSoftmacIfc {#WlanSoftmacIfc}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=478)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>


### NotifyScanComplete {#WlanSoftmacIfc.NotifyScanComplete}

<p>Reports completion of a scan associated with the unique <code>scan_id</code>. <code>status</code>
indicates whether the scan completed successfully, failed due to an error,
or was cancelled.</p>
<p>Return status indicates the reason for scan completion:
ZX_OK: All channels were scanned successfully.
ZX_ERR_CANCELLED: The scan was terminated by a user request, either an
explicit WlanSoftmac.CancelScan() or the initiation of an
incompatible request (e.g. connect).
ZX_ERR_OUT_OF_RANGE: The scan request included a prohibited channel.
This may be due to the current country setting.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacIfc.NotifyScanComplete_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacIfcBaseNotifyScanCompleteRequest'>WlanSoftmacIfcBaseNotifyScanCompleteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacIfc.NotifyScanComplete_Response}

&lt;EMPTY&gt;

### Recv {#WlanSoftmacIfc.Recv}

<p>Forward up a packet received over the wireless medium.</p>



#### Request {#WlanSoftmacIfc.Recv_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>packet</code></td>
            <td>
                <code><a class='link' href='#WlanRxPacket'>WlanRxPacket</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacIfc.Recv_Response}

&lt;EMPTY&gt;

### ReportTxResult {#WlanSoftmacIfc.ReportTxResult}

<p>Reports the result of an attempted transmission.</p>
<p>A device driver indicates support for <code>ReportTxResult()</code> using
<code>fuchsia.wlan.common/DeviceExtension.report_tx_result_supported</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacIfc.ReportTxResult_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>tx_result</code></td>
            <td>
                <code><a class='link' href='#WlanTxResult'>WlanTxResult</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacIfc.ReportTxResult_Response}

&lt;EMPTY&gt;

## WlanSoftmacIfcBase {#WlanSoftmacIfcBase}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=340)*
<p>Protocol containing methods common to both <code>WlanSoftmacIfc</code> and <code>WlanSoftmacIfcBridge</code>.</p>
<p>The <code>WlanSoftmacIfc</code> and <code>WlanSoftmacIfcBridge</code> protocols have common methods, as the latter
generally forwards <code>WlanSoftmacIfc</code> requests received in the wlansoftmac driver
to <code>WlanSoftmacIfcBridge</code> requests in the bridged driver. Composing this
protocol into <code>WlanSoftmacIfc</code> and <code>WlanSoftmacIfcBridge</code> minimizes the duplication of method
definitions (and associated request conversions that would be caused by such duplication).</p>
<p><strong>This protocol is not implemented directly by any component.</strong> It is composed into <code>WlanSoftmacIfc</code>
and <code>WlanSoftmacIfcBridge</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### NotifyScanComplete {#WlanSoftmacIfcBase.NotifyScanComplete}

<p>Reports completion of a scan associated with the unique <code>scan_id</code>. <code>status</code>
indicates whether the scan completed successfully, failed due to an error,
or was cancelled.</p>
<p>Return status indicates the reason for scan completion:
ZX_OK: All channels were scanned successfully.
ZX_ERR_CANCELLED: The scan was terminated by a user request, either an
explicit WlanSoftmac.CancelScan() or the initiation of an
incompatible request (e.g. connect).
ZX_ERR_OUT_OF_RANGE: The scan request included a prohibited channel.
This may be due to the current country setting.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacIfcBase.NotifyScanComplete_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacIfcBaseNotifyScanCompleteRequest'>WlanSoftmacIfcBaseNotifyScanCompleteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacIfcBase.NotifyScanComplete_Response}

&lt;EMPTY&gt;

### ReportTxResult {#WlanSoftmacIfcBase.ReportTxResult}

<p>Reports the result of an attempted transmission.</p>
<p>A device driver indicates support for <code>ReportTxResult()</code> using
<code>fuchsia.wlan.common/DeviceExtension.report_tx_result_supported</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacIfcBase.ReportTxResult_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>tx_result</code></td>
            <td>
                <code><a class='link' href='#WlanTxResult'>WlanTxResult</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacIfcBase.ReportTxResult_Response}

&lt;EMPTY&gt;

## WlanSoftmacIfcBridge {#WlanSoftmacIfcBridge}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=377)*
<p>Protocol that transports <code>WlanSoftmacIfc</code> requests from the wlansoftmac driver to
the bridged driver.</p>
<p>This protocol should always be available at HEAD since it's intended to be an in-tree only protocol.
This protocol only exists because wlansoftmac cannot be implemented in Rust and must interact with
the wlansoftmac-c, wlansoftmac-rust, and wlan-mlme Rust crates.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### NotifyScanComplete {#WlanSoftmacIfcBridge.NotifyScanComplete}

<p>Reports completion of a scan associated with the unique <code>scan_id</code>. <code>status</code>
indicates whether the scan completed successfully, failed due to an error,
or was cancelled.</p>
<p>Return status indicates the reason for scan completion:
ZX_OK: All channels were scanned successfully.
ZX_ERR_CANCELLED: The scan was terminated by a user request, either an
explicit WlanSoftmac.CancelScan() or the initiation of an
incompatible request (e.g. connect).
ZX_ERR_OUT_OF_RANGE: The scan request included a prohibited channel.
This may be due to the current country setting.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacIfcBridge.NotifyScanComplete_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacIfcBaseNotifyScanCompleteRequest'>WlanSoftmacIfcBaseNotifyScanCompleteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacIfcBridge.NotifyScanComplete_Response}

&lt;EMPTY&gt;

### ReportTxResult {#WlanSoftmacIfcBridge.ReportTxResult}

<p>Reports the result of an attempted transmission.</p>
<p>A device driver indicates support for <code>ReportTxResult()</code> using
<code>fuchsia.wlan.common/DeviceExtension.report_tx_result_supported</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacIfcBridge.ReportTxResult_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>tx_result</code></td>
            <td>
                <code><a class='link' href='#WlanTxResult'>WlanTxResult</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanSoftmacIfcBridge.ReportTxResult_Response}

&lt;EMPTY&gt;

### StopBridgedDriver {#WlanSoftmacIfcBridge.StopBridgedDriver}

<p>Stop the bridged driver.</p>
<p>Calling this method causes both the server end of this protocol (<code>WlanSoftmacIfcBridge</code>)
to close and the client end of <code>WlanSoftmacBridge</code> to close. The server will not return a
response from this method until after processing all queued events.</p>
<p>In practice, the wlansoftmac driver calls this method during unbind.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanSoftmacIfcBridge.StopBridgedDriver_Request}

&lt;EMPTY&gt;


#### Response {#WlanSoftmacIfcBridge.StopBridgedDriver_Response}

&lt;EMPTY&gt;

## WlanTx {#WlanTx}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=465)*
<p>Protocol for sending a WLAN frame from the bridged wlansoftmac
driver to the wlansoftmac driver.</p>
<h1>Experimental</h1>
<p>This protocol is implemented as a foreign function interface (FFI)
between the wlansoftmac driver and the bridged driver solely to improve
the performance of processing data frames through the wlan-mlme library.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Transfer {#WlanTx.Transfer}




#### Request {#WlanTx.Transfer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanTxTransferRequest'>WlanTxTransferRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanTx.Transfer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanTx_Transfer_Result'>WlanTx_Transfer_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### EthernetRx_Transfer_Response  {#EthernetRx_Transfer_Response data-text="EthernetRx_Transfer_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=404)*

&lt;EMPTY&gt;

### EthernetTx_Transfer_Response  {#EthernetTx_Transfer_Response data-text="EthernetTx_Transfer_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=434)*

&lt;EMPTY&gt;

### WlanRxInfo  {#WlanRxInfo data-text="WlanRxInfo"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=196)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanRxInfo.rx_flags">
            <td><code>rx_flags</code></td>
            <td>
                <code><a class='link' href='#WlanRxInfoFlags'>WlanRxInfoFlags</a></code>
            </td>
            <td><p>Receive flags. These represent boolean flags as opposed to enums or value-based info which
are represented below. Values should be taken from the WLAN_RX_INFO_FLAGS_&#42; enum.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanRxInfo.valid_fields">
            <td><code>valid_fields</code></td>
            <td>
                <code><a class='link' href='#WlanRxInfoValid'>WlanRxInfoValid</a></code>
            </td>
            <td><p>Bitmask indicating which of the following fields are valid in this struct. Reserved flags
must be zero.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanRxInfo.phy">
            <td><code>phy</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#WlanPhyType'>WlanPhyType</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanRxInfo.data_rate">
            <td><code>data_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The data rate of the device, measured in units of 0.5 Mb/s.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanRxInfo.channel">
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#WlanChannel'>WlanChannel</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanRxInfo.mcs">
            <td><code>mcs</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The modulation and coding scheme index of the device at the time of the operation. Depends
on the PHY format and channel width.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanRxInfo.rssi_dbm">
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td><p>Received Signal Strength Indicator.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanRxInfo.snr_dbh">
            <td><code>snr_dbh</code></td>
            <td>
                <code>int16</code>
            </td>
            <td><p>Signal-to-Noise Ratio, in 0.5 dB.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanRxPacket  {#WlanRxPacket data-text="WlanRxPacket"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=314)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanRxPacket.mac_frame">
            <td><code>mac_frame</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanRxPacket.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#WlanRxInfo'>WlanRxInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanSoftmacBase_CancelScan_Response  {#WlanSoftmacBase_CancelScan_Response data-text="WlanSoftmacBase_CancelScan_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=859)*

&lt;EMPTY&gt;

### WlanSoftmacBase_ClearAssociation_Response  {#WlanSoftmacBase_ClearAssociation_Response data-text="WlanSoftmacBase_ClearAssociation_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=780)*

&lt;EMPTY&gt;

### WlanSoftmacBase_DisableBeaconing_Response  {#WlanSoftmacBase_DisableBeaconing_Response data-text="WlanSoftmacBase_DisableBeaconing_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=748)*

&lt;EMPTY&gt;

### WlanSoftmacBase_EnableBeaconing_Response  {#WlanSoftmacBase_EnableBeaconing_Response data-text="WlanSoftmacBase_EnableBeaconing_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=743)*

&lt;EMPTY&gt;

### WlanSoftmacBase_InstallKey_Response  {#WlanSoftmacBase_InstallKey_Response data-text="WlanSoftmacBase_InstallKey_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=758)*

&lt;EMPTY&gt;

### WlanSoftmacBase_JoinBss_Response  {#WlanSoftmacBase_JoinBss_Response data-text="WlanSoftmacBase_JoinBss_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=713)*

&lt;EMPTY&gt;

### WlanSoftmacBase_NotifyAssociationComplete_Response  {#WlanSoftmacBase_NotifyAssociationComplete_Response data-text="WlanSoftmacBase_NotifyAssociationComplete_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=773)*

&lt;EMPTY&gt;

### WlanSoftmacBase_QueryDiscoverySupport_Response  {#WlanSoftmacBase_QueryDiscoverySupport_Response data-text="WlanSoftmacBase_QueryDiscoverySupport_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=653)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanSoftmacBase_QueryDiscoverySupport_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#DiscoverySupport'>DiscoverySupport</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanSoftmacBase_QueryMacSublayerSupport_Response  {#WlanSoftmacBase_QueryMacSublayerSupport_Response data-text="WlanSoftmacBase_QueryMacSublayerSupport_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=666)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanSoftmacBase_QueryMacSublayerSupport_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#MacSublayerSupport'>MacSublayerSupport</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanSoftmacBase_QuerySecuritySupport_Response  {#WlanSoftmacBase_QuerySecuritySupport_Response data-text="WlanSoftmacBase_QuerySecuritySupport_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=674)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanSoftmacBase_QuerySecuritySupport_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#SecuritySupport'>SecuritySupport</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanSoftmacBase_QuerySpectrumManagementSupport_Response  {#WlanSoftmacBase_QuerySpectrumManagementSupport_Response data-text="WlanSoftmacBase_QuerySpectrumManagementSupport_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=683)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanSoftmacBase_QuerySpectrumManagementSupport_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#SpectrumManagementSupport'>SpectrumManagementSupport</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanSoftmacBase_SetChannel_Response  {#WlanSoftmacBase_SetChannel_Response data-text="WlanSoftmacBase_SetChannel_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=698)*

&lt;EMPTY&gt;

### WlanSoftmacBase_UpdateWmmParameters_Response  {#WlanSoftmacBase_UpdateWmmParameters_Response data-text="WlanSoftmacBase_UpdateWmmParameters_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=868)*

&lt;EMPTY&gt;

### WlanSoftmacBridge_Start_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanSoftmacBridge_Start_Response data-text="WlanSoftmacBridge_Start_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=929)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanSoftmacBridge_Start_Response.sme_channel">
            <td><code>sme_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanSoftmac_QueueTx_Response  {#WlanSoftmac_QueueTx_Response data-text="WlanSoftmac_QueueTx_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=1015)*

&lt;EMPTY&gt;

### WlanSoftmac_Start_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanSoftmac_Start_Response data-text="WlanSoftmac_Start_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=996)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanSoftmac_Start_Response.sme_channel">
            <td><code>sme_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanTxInfo  {#WlanTxInfo data-text="WlanTxInfo"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=249)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanTxInfo.tx_flags">
            <td><code>tx_flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Transmit flags. These represent boolean options as opposed to enums or other value-based
info which are represented below. Values should be taken from the WLAN_TX_INFO_FLAGS_&#42; enum.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanTxInfo.valid_fields">
            <td><code>valid_fields</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Bitmask indicating which of the following fields are valid in this struct. Reserved flags
must be zero. Values for fields not indicated by a flag may be chosen at the discretion of
the softmac driver.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanTxInfo.tx_vector_idx">
            <td><code>tx_vector_idx</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanTxInfo.phy">
            <td><code>phy</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#WlanPhyType'>WlanPhyType</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanTxInfo.channel_bandwidth">
            <td><code>channel_bandwidth</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ChannelBandwidth'>ChannelBandwidth</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanTxInfo.mcs">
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
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=321)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanTxPacket.mac_frame">
            <td><code>mac_frame</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanTxPacket.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#WlanTxInfo'>WlanTxInfo</a></code>
            </td>
            <td><p>Additional data needed to transmit the packet.
TODO(https://fxbug.dev/42056823): This field is ignored by iwlwifi.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanTxResult  {#WlanTxResult data-text="WlanTxResult"}
*Defined in [fuchsia.wlan.softmac/tx.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/tx.fidl;l=35)*
<p>TX status reports are used by the Minstrel rate selection algorithm
Tests should use the default value in //src/connectivity/wlan/testing/hw-sim/src/lib.rs</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanTxResult.tx_result_entry">
            <td><code>tx_result_entry</code></td>
            <td>
                <code>array&lt;<a class='link' href='#WlanTxResultEntry'>WlanTxResultEntry</a>,&nbsp;8&gt;</code>
            </td>
            <td><p>up to 8 different tx_result_entry for one PPDU frame.
WLAN_TX_VECTOR_IDX_INVALID indicates no more entries.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanTxResult.peer_addr">
            <td><code>peer_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>Destination mac address, or addr1 in packet NEXTer.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanTxResult.result_code">
            <td><code>result_code</code></td>
            <td>
                <code><a class='link' href='#WlanTxResultCode'>WlanTxResultCode</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanTxResultEntry  {#WlanTxResultEntry data-text="WlanTxResultEntry"}
*Defined in [fuchsia.wlan.softmac/tx.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/tx.fidl;l=16)*
<p>One entry in a WlanTxResult report. Indicates a number of attempted transmissions on
a particular tx vector, but does not imply successful transmission.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanTxResultEntry.tx_vector_idx">
            <td><code>tx_vector_idx</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanTxResultEntry.attempts">
            <td><code>attempts</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Number of total attempts with this specific tx vector, including successful attempts.
DDK assumes the number of attempts per packet will not exceed 255. (typically &lt;= 8)</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanTx_Transfer_Response  {#WlanTx_Transfer_Response data-text="WlanTx_Transfer_Response"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=472)*

&lt;EMPTY&gt;


## **ENUMS**

### WlanProtection [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanProtection data-text="WlanProtection"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=279)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanProtection.NONE">
<td><h3 id="WlanProtection.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="WlanProtection.RX">
<td><h3 id="WlanProtection.RX" class="add-link hide-from-toc">RX</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WlanProtection.TX">
<td><h3 id="WlanProtection.TX" class="add-link hide-from-toc">TX</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="WlanProtection.RX_TX">
<td><h3 id="WlanProtection.RX_TX" class="add-link hide-from-toc">RX_TX</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### WlanTxResultCode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanTxResultCode data-text="WlanTxResultCode"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.softmac/tx.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/tx.fidl;l=25)*
<p>Outcome of a packet transmission.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanTxResultCode.FAILED">
<td><h3 id="WlanTxResultCode.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>0</code></td>
            <td><p>ACK was not received or transmission otherwise failed.</p>
</td>
        </tr>
        <tr id="WlanTxResultCode.SUCCESS">
<td><h3 id="WlanTxResultCode.SUCCESS" class="add-link hide-from-toc">SUCCESS</h3></td>
            <td><code>1</code></td>
            <td><p>ACK was received from peer.</p>
</td>
        </tr>
</table>


## **TABLES**

### DiscoverySupport  {#DiscoverySupport data-text="DiscoverySupport"}


*Defined in [fuchsia.wlan.softmac/features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/features.fidl;l=29)*
<p>Features related to discovery of potential BSSs.
See IEEE 802.11-2016 11.1.4.2 and 11.1.4.3.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DiscoverySupport.scan_offload">
<td><h3 id="DiscoverySupport.scan_offload" class="add-link hide-from-toc">1</h3></td>
            <td><code>scan_offload</code></td>
            <td>
                <code><a class='link' href='#ScanOffloadExtension'>ScanOffloadExtension</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DiscoverySupport.probe_response_offload">
<td><h3 id="DiscoverySupport.probe_response_offload" class="add-link hide-from-toc">2</h3></td>
            <td><code>probe_response_offload</code></td>
            <td>
                <code><a class='link' href='#ProbeResponseOffloadExtension'>ProbeResponseOffloadExtension</a></code>
            </td>
            <td></td>
        </tr>
</table>

### EthernetRxTransferRequest  {#EthernetRxTransferRequest data-text="EthernetRxTransferRequest"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=401)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EthernetRxTransferRequest.packet_address">
<td><h3 id="EthernetRxTransferRequest.packet_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>packet_address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="EthernetRxTransferRequest.packet_size">
<td><h3 id="EthernetRxTransferRequest.packet_size" class="add-link hide-from-toc">2</h3></td>
            <td><code>packet_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### EthernetTxTransferRequest  {#EthernetTxTransferRequest data-text="EthernetTxTransferRequest"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=428)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EthernetTxTransferRequest.packet_address">
<td><h3 id="EthernetTxTransferRequest.packet_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>packet_address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="EthernetTxTransferRequest.packet_size">
<td><h3 id="EthernetTxTransferRequest.packet_size" class="add-link hide-from-toc">2</h3></td>
            <td><code>packet_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="EthernetTxTransferRequest.async_id">
<td><h3 id="EthernetTxTransferRequest.async_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>async_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="EthernetTxTransferRequest.borrowed_operation">
<td><h3 id="EthernetTxTransferRequest.borrowed_operation" class="add-link hide-from-toc">4</h3></td>
            <td><code>borrowed_operation</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="EthernetTxTransferRequest.complete_borrowed_operation">
<td><h3 id="EthernetTxTransferRequest.complete_borrowed_operation" class="add-link hide-from-toc">5</h3></td>
            <td><code>complete_borrowed_operation</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### ProbeResponseOffloadExtension  {#ProbeResponseOffloadExtension data-text="ProbeResponseOffloadExtension"}


*Defined in [fuchsia.wlan.softmac/features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/features.fidl;l=21)*
<p>Indicates where and how probe responses are to be handled.
See IEEE 802.11-2016 11.1.4.3.
This is a discovery extension, expected to be used for softmac only.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProbeResponseOffloadExtension.supported">
<td><h3 id="ProbeResponseOffloadExtension.supported" class="add-link hide-from-toc">1</h3></td>
            <td><code>supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, driver responds to probe requests; otherwise MLME must respond.</p>
</td>
        </tr>
</table>

### ScanOffloadExtension  {#ScanOffloadExtension data-text="ScanOffloadExtension"}


*Defined in [fuchsia.wlan.softmac/features.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/features.fidl;l=10)*
<p>Indicates where and how scan logic is orchestrated.
See IEEE 802.11-2016 11.1.4.2 and 11.1.4.3.
This is a discovery extension, expected to be used for softmac only.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScanOffloadExtension.supported">
<td><h3 id="ScanOffloadExtension.supported" class="add-link hide-from-toc">1</h3></td>
            <td><code>supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, driver orchestrates scans; otherwise MLME must do so.</p>
</td>
        </tr>
        <tr id="ScanOffloadExtension.scan_cancel_supported">
<td><h3 id="ScanOffloadExtension.scan_cancel_supported" class="add-link hide-from-toc">2</h3></td>
            <td><code>scan_cancel_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanAssociationConfig  {#WlanAssociationConfig data-text="WlanAssociationConfig"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=588)*
<p>Argument table to be passed as the single argument to
WlanSoftmac.NotifyAssociationComplete.
All information here is relevant only in the context of the association with
the given peer_addr.
All fields in this table are required unless stated otherwise.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanAssociationConfig.bssid">
<td><h3 id="WlanAssociationConfig.bssid" class="add-link hide-from-toc">1</h3></td>
            <td><code>bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The MAC address of the peer with which we are now associated.</p>
</td>
        </tr>
        <tr id="WlanAssociationConfig.aid">
<td><h3 id="WlanAssociationConfig.aid" class="add-link hide-from-toc">2</h3></td>
            <td><code>aid</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>A unique identifier for this specific association. This is unique among
active associations, not necessarily historical ones.</p>
</td>
        </tr>
        <tr id="WlanAssociationConfig.listen_interval">
<td><h3 id="WlanAssociationConfig.listen_interval" class="add-link hide-from-toc">3</h3></td>
            <td><code>listen_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanAssociationConfig.channel">
<td><h3 id="WlanAssociationConfig.channel" class="add-link hide-from-toc">4</h3></td>
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#WlanChannel'>WlanChannel</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>
</td>
        </tr>
        <tr id="WlanAssociationConfig.qos">
<td><h3 id="WlanAssociationConfig.qos" class="add-link hide-from-toc">5</h3></td>
            <td><code>qos</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>QoS capable and parameters</p>
</td>
        </tr>
        <tr id="WlanAssociationConfig.wmm_params">
<td><h3 id="WlanAssociationConfig.wmm_params" class="add-link hide-from-toc">6</h3></td>
            <td><code>wmm_params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.driver/'>fuchsia.wlan.driver</a>/<a class='link' href='../fuchsia.wlan.driver/#WlanWmmParameters'>WlanWmmParameters</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="WlanAssociationConfig.rates">
<td><h3 id="WlanAssociationConfig.rates" class="add-link hide-from-toc">7</h3></td>
            <td><code>rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;:263</code>
            </td>
            <td><p>Concatenation of SupportedRates and ExtendedSupportedRates
IEEE Std 802.11-2016, 9.4.2.3 &amp; 9.4.2.13</p>
</td>
        </tr>
        <tr id="WlanAssociationConfig.capability_info">
<td><h3 id="WlanAssociationConfig.capability_info" class="add-link hide-from-toc">8</h3></td>
            <td><code>capability_info</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>IEEE Std 802.11-2016, 9.4.1.4</p>
</td>
        </tr>
        <tr id="WlanAssociationConfig.ht_cap">
<td><h3 id="WlanAssociationConfig.ht_cap" class="add-link hide-from-toc">9</h3></td>
            <td><code>ht_cap</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#HtCapabilities'>HtCapabilities</a></code>
            </td>
            <td><p>IEEE Std 802.11-2016, 9.4.2.56, 57
Rx MCS Bitmask in Supported MCS Set field represents the set of MCS
the peer can receive at from this device, considering this device's Tx capability.</p>
</td>
        </tr>
        <tr id="WlanAssociationConfig.ht_op">
<td><h3 id="WlanAssociationConfig.ht_op" class="add-link hide-from-toc">10</h3></td>
            <td><code>ht_op</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#HtOperation'>HtOperation</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanAssociationConfig.vht_cap">
<td><h3 id="WlanAssociationConfig.vht_cap" class="add-link hide-from-toc">11</h3></td>
            <td><code>vht_cap</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#VhtCapabilities'>VhtCapabilities</a></code>
            </td>
            <td><p>IEEE Std 802.11-2016, 9.4.2.158, 159</p>
</td>
        </tr>
        <tr id="WlanAssociationConfig.vht_op">
<td><h3 id="WlanAssociationConfig.vht_op" class="add-link hide-from-toc">12</h3></td>
            <td><code>vht_op</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#VhtOperation'>VhtOperation</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanKeyConfiguration  {#WlanKeyConfiguration data-text="WlanKeyConfiguration"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=288)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanKeyConfiguration.protection">
<td><h3 id="WlanKeyConfiguration.protection" class="add-link hide-from-toc">1</h3></td>
            <td><code>protection</code></td>
            <td>
                <code><a class='link' href='#WlanProtection'>WlanProtection</a></code>
            </td>
            <td><p>Which path to protect: None, TX, RX, or TX and RX.</p>
</td>
        </tr>
        <tr id="WlanKeyConfiguration.cipher_oui">
<td><h3 id="WlanKeyConfiguration.cipher_oui" class="add-link hide-from-toc">2</h3></td>
            <td><code>cipher_oui</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;3&gt;</code>
            </td>
            <td><p>IEEE Cipher suite selector.
See IEEE Std 802.11-2016, 9.4.2.25.2, Table 9-131</p>
</td>
        </tr>
        <tr id="WlanKeyConfiguration.cipher_type">
<td><h3 id="WlanKeyConfiguration.cipher_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>cipher_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanKeyConfiguration.key_type">
<td><h3 id="WlanKeyConfiguration.key_type" class="add-link hide-from-toc">4</h3></td>
            <td><code>key_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#KeyType'>KeyType</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="WlanKeyConfiguration.peer_addr">
<td><h3 id="WlanKeyConfiguration.peer_addr" class="add-link hide-from-toc">5</h3></td>
            <td><code>peer_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The peer MAC address for pairwise and peer keys.
For group keys this value is always the broadcast address.</p>
</td>
        </tr>
        <tr id="WlanKeyConfiguration.key_idx">
<td><h3 id="WlanKeyConfiguration.key_idx" class="add-link hide-from-toc">6</h3></td>
            <td><code>key_idx</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Index for rotating keys, e.g. group keys.
This value is always 0 for key types which aren't rotating, e.g. pairwise keys.</p>
</td>
        </tr>
        <tr id="WlanKeyConfiguration.key">
<td><h3 id="WlanKeyConfiguration.key" class="add-link hide-from-toc">7</h3></td>
            <td><code>key</code></td>
            <td>
                <code>vector&lt;uint8&gt;:32</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanKeyConfiguration.rsc">
<td><h3 id="WlanKeyConfiguration.rsc" class="add-link hide-from-toc">8</h3></td>
            <td><code>rsc</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Receive Sequence Counter for group keys only.
In all other cases the RSC will be 0.</p>
</td>
        </tr>
</table>

### WlanRxTransferRequest  {#WlanRxTransferRequest data-text="WlanRxTransferRequest"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=447)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanRxTransferRequest.packet_address">
<td><h3 id="WlanRxTransferRequest.packet_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>packet_address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanRxTransferRequest.packet_size">
<td><h3 id="WlanRxTransferRequest.packet_size" class="add-link hide-from-toc">2</h3></td>
            <td><code>packet_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanRxTransferRequest.packet_info">
<td><h3 id="WlanRxTransferRequest.packet_info" class="add-link hide-from-toc">3</h3></td>
            <td><code>packet_info</code></td>
            <td>
                <code><a class='link' href='#WlanRxInfo'>WlanRxInfo</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanRxTransferRequest.async_id">
<td><h3 id="WlanRxTransferRequest.async_id" class="add-link hide-from-toc">4</h3></td>
            <td><code>async_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanRxTransferRequest.arena">
<td><h3 id="WlanRxTransferRequest.arena" class="add-link hide-from-toc">5</h3></td>
            <td><code>arena</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBandCapability  {#WlanSoftmacBandCapability data-text="WlanSoftmacBandCapability"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=13)*
<p>Describes the capabilities of a SoftMAC on a particular band.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBandCapability.band">
<td><h3 id="WlanSoftmacBandCapability.band" class="add-link hide-from-toc">1</h3></td>
            <td><code>band</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#WlanBand'>WlanBand</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>
</td>
        </tr>
        <tr id="WlanSoftmacBandCapability.basic_rate_count">
<td><h3 id="WlanSoftmacBandCapability.basic_rate_count" class="add-link hide-from-toc">2</h3></td>
            <td><code>basic_rate_count</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Count of supported basic rates. If the <code>basic_rate_list</code> field is
present, then this field <strong>must</strong> also be present and <strong>must</strong> be
consistent with the <code>basic_rate_list</code> field.</p>
<h1>Deprecation</h1>
<p>This field has been replaced by <code>basic_rates</code>. Servers (i.e., drivers)
that target platform versions wherein <code>basic_rate_count</code> is deprecated
should omit it and write basic rates to the <code>basic_rates</code> field instead.
Clients attempt to read <code>basic_rates</code> before <code>basic_rate_count</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 15</span></div>
</td>
        </tr>
        <tr id="WlanSoftmacBandCapability.basic_rate_list">
<td><h3 id="WlanSoftmacBandCapability.basic_rate_list" class="add-link hide-from-toc">3</h3></td>
            <td><code>basic_rate_list</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;12&gt;</code>
            </td>
            <td><p>Set of supported basic rates in units of 500 Kbit/s (as defined in IEEE
Std 802.11-2016, 9.4.2.3), e.g., 0x02 represents 1 Mbps. This set
represents all of the non-HT rates that the device supports for both
transmitting and receiving.</p>
<p>The count of rates present in this field <strong>must</strong> be consistent with the
<code>basic_rate_count</code> field when present.</p>
<h1>Deprecation</h1>
<p>This field has been replaced by <code>basic_rates</code>. Servers (i.e., drivers)
that target platform versions wherein <code>basic_rate_list</code> is deprecated
should omit it and write basic rates to the <code>basic_rates</code> field instead.
Clients attempt to read <code>basic_rates</code> before <code>basic_rate_list</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 15</span></div>
</td>
        </tr>
        <tr id="WlanSoftmacBandCapability.ht_supported">
<td><h3 id="WlanSoftmacBandCapability.ht_supported" class="add-link hide-from-toc">4</h3></td>
            <td><code>ht_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Determines if the <code>ht_caps</code> fields should be read by clients. If the
device supports HT PHY mode, then <code>ht_supported</code> <strong>must</strong> be true and
the <code>ht_caps</code> field <strong>must</strong> be set and provide data that describes HT
capabilities. Any other configuration of these fields means that the
device does <strong>not</strong> support HT PHY mode. See <code>HtCapabilities</code>.</p>
<h1>Deprecation</h1>
<p>This field determines whether or not the <code>ht_caps</code> field is read by
clients, but is not strictly necessary as table fields like <code>ht_caps</code>
may be set or unset. Servers (i.e., drivers) that target platform
versions wherein <code>ht_supported</code> is deprecated should always set the
field to true and set <code>ht_caps</code> if the device supports HT PHY mode or
unset <code>ht_caps</code> if the device does not.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 15</span></div>
</td>
        </tr>
        <tr id="WlanSoftmacBandCapability.ht_caps">
<td><h3 id="WlanSoftmacBandCapability.ht_caps" class="add-link hide-from-toc">5</h3></td>
            <td><code>ht_caps</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#HtCapabilities'>HtCapabilities</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBandCapability.vht_supported">
<td><h3 id="WlanSoftmacBandCapability.vht_supported" class="add-link hide-from-toc">6</h3></td>
            <td><code>vht_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Determines if the <code>vht_caps</code> fields should be read by clients. If the
device supports VHT PHY mode, then <code>vht_supported</code> <strong>must</strong> be true and
the <code>vht_caps</code> field <strong>must</strong> be set and provide data that describes VHT
capabilities. Any other configuration of these fields means that the
device does <strong>not</strong> support VHT PHY mode. See <code>VhtCapabilities</code>.</p>
<h1>Deprecation</h1>
<p>This field determines whether or not the <code>vht_caps</code> field is read by
clients, but is not strictly necessary as table fields like <code>vht_caps</code>
may be set or unset. Servers (i.e., drivers) that target platform
versions wherein <code>vht_supported</code> is deprecated should always set the
field to true and set <code>vht_caps</code> if the device supports VHT PHY mode or
unset <code>vht_caps</code> if the device does not.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 15</span></div>
</td>
        </tr>
        <tr id="WlanSoftmacBandCapability.vht_caps">
<td><h3 id="WlanSoftmacBandCapability.vht_caps" class="add-link hide-from-toc">7</h3></td>
            <td><code>vht_caps</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#VhtCapabilities'>VhtCapabilities</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBandCapability.operating_channel_count">
<td><h3 id="WlanSoftmacBandCapability.operating_channel_count" class="add-link hide-from-toc">8</h3></td>
            <td><code>operating_channel_count</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Count of operating channels. If the <code>operating_channel_list</code> field is
present, then this field <strong>must</strong> also be present and <strong>must</strong> be
consistent with the <code>operating_channel_list</code> field.</p>
<h1>Deprecation</h1>
<p>This field has been replaced by <code>operating_channels</code>. Servers (i.e.,
drivers) that target platform versions wherein <code>operating_channel_count</code>
is deprecated should omit it and write operating channels to the
<code>operating_channels</code> field instead. Clients attempt to read
<code>operating_channels</code> before <code>operating_channel_count</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 15</span></div>
</td>
        </tr>
        <tr id="WlanSoftmacBandCapability.operating_channel_list">
<td><h3 id="WlanSoftmacBandCapability.operating_channel_list" class="add-link hide-from-toc">9</h3></td>
            <td><code>operating_channel_list</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;256&gt;</code>
            </td>
            <td><p>Set of valid operating channels per regulatory information as determined
by the device driver during iface creation. An operating channel refers
to a channel on which APs may transmit beacon frames.</p>
<p>The count of channels present in this field <strong>must</strong> be consistent with
the <code>operating_channel_count</code> field when present.</p>
<h1>Deprecation</h1>
<p>This field has been replaced by <code>operating_channels</code>. Servers (i.e.,
drivers) that target platform versions wherein <code>operating_channel_list</code>
is deprecated should omit it and write operating channels to the
<code>operating_channels</code> field instead. Clients attempt to read
<code>operating_channels</code> before <code>operating_channel_list</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 15</span></div>
</td>
        </tr>
        <tr id="WlanSoftmacBandCapability.basic_rates">
<td><h3 id="WlanSoftmacBandCapability.basic_rates" class="add-link hide-from-toc">10</h3></td>
            <td><code>basic_rates</code></td>
            <td>
                <code>vector&lt;uint8&gt;:12</code>
            </td>
            <td><p>Set of supported basic rates in units of 500 Kbit/s (as defined in IEEE
Std 802.11-2016, 9.4.2.3), e.g., 0x02 represents 1 Mbps. This set
represents all of the non-HT rates that the device supports for both
transmitting and receiving.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>
</td>
        </tr>
        <tr id="WlanSoftmacBandCapability.operating_channels">
<td><h3 id="WlanSoftmacBandCapability.operating_channels" class="add-link hide-from-toc">11</h3></td>
            <td><code>operating_channels</code></td>
            <td>
                <code>vector&lt;uint8&gt;:256</code>
            </td>
            <td><p>Set of valid operating channels per regulatory information as determined
by the device driver during iface creation. An operating channel refers
to a channel on which APs may transmit beacon frames.</p>
<p>The client must use this set to determine the efficacy of subsequent
requests to scan a subset of channels using the iface or to determine
which operating channel to use when starting an AP.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>
</td>
        </tr>
</table>

### WlanSoftmacBaseCancelScanRequest  {#WlanSoftmacBaseCancelScanRequest data-text="WlanSoftmacBaseCancelScanRequest"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=857)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBaseCancelScanRequest.scan_id">
<td><h3 id="WlanSoftmacBaseCancelScanRequest.scan_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>scan_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBaseClearAssociationRequest  {#WlanSoftmacBaseClearAssociationRequest data-text="WlanSoftmacBaseClearAssociationRequest"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=778)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBaseClearAssociationRequest.peer_addr">
<td><h3 id="WlanSoftmacBaseClearAssociationRequest.peer_addr" class="add-link hide-from-toc">1</h3></td>
            <td><code>peer_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBaseEnableBeaconingRequest  {#WlanSoftmacBaseEnableBeaconingRequest data-text="WlanSoftmacBaseEnableBeaconingRequest"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=731)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBaseEnableBeaconingRequest.packet_template">
<td><h3 id="WlanSoftmacBaseEnableBeaconingRequest.packet_template" class="add-link hide-from-toc">1</h3></td>
            <td><code>packet_template</code></td>
            <td>
                <code><a class='link' href='#WlanTxPacket'>WlanTxPacket</a></code>
            </td>
            <td><p>Beacon template. Since this is a template, some packet content can
only contain minimal valid information, because the content is later
modified by hardware, firmware, or software.</p>
</td>
        </tr>
        <tr id="WlanSoftmacBaseEnableBeaconingRequest.tim_ele_offset">
<td><h3 id="WlanSoftmacBaseEnableBeaconingRequest.tim_ele_offset" class="add-link hide-from-toc">2</h3></td>
            <td><code>tim_ele_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>TIM offset to the start of the <code>packet_template</code> field in bytes.
This must index the first byte of the TIM IE, which is the tag ID.</p>
</td>
        </tr>
        <tr id="WlanSoftmacBaseEnableBeaconingRequest.beacon_interval">
<td><h3 id="WlanSoftmacBaseEnableBeaconingRequest.beacon_interval" class="add-link hide-from-toc">3</h3></td>
            <td><code>beacon_interval</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Beacon interval period in TU.</p>
</td>
        </tr>
</table>

### WlanSoftmacBaseSetChannelRequest  {#WlanSoftmacBaseSetChannelRequest data-text="WlanSoftmacBaseSetChannelRequest"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=696)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBaseSetChannelRequest.channel">
<td><h3 id="WlanSoftmacBaseSetChannelRequest.channel" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#WlanChannel'>WlanChannel</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBaseStartPassiveScanRequest  {#WlanSoftmacBaseStartPassiveScanRequest data-text="WlanSoftmacBaseStartPassiveScanRequest"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=797)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBaseStartPassiveScanRequest.channels">
<td><h3 id="WlanSoftmacBaseStartPassiveScanRequest.channels" class="add-link hide-from-toc">1</h3></td>
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;uint8&gt;:256</code>
            </td>
            <td><p>List of channels to scan on. An empty list of channels will cause a
scan request to immediately return ZX_ERR_INVALID_ARGS.</p>
<p>Invalid channel numbers will be silently ignored. The validity of a channel
number depends on the current regulatory region, and a SoftMAC driver cannot
always determine the region setting. This is especially the case when
firmware changes the region setting dynamically.</p>
<p>This is a required parameter.</p>
</td>
        </tr>
        <tr id="WlanSoftmacBaseStartPassiveScanRequest.min_channel_time">
<td><h3 id="WlanSoftmacBaseStartPassiveScanRequest.min_channel_time" class="add-link hide-from-toc">2</h3></td>
            <td><code>min_channel_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Minimum duration to spend on each channel during the scan.</p>
</td>
        </tr>
        <tr id="WlanSoftmacBaseStartPassiveScanRequest.max_channel_time">
<td><h3 id="WlanSoftmacBaseStartPassiveScanRequest.max_channel_time" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_channel_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Maximum duration to spend on each channel during the scan.</p>
</td>
        </tr>
        <tr id="WlanSoftmacBaseStartPassiveScanRequest.min_home_time">
<td><h3 id="WlanSoftmacBaseStartPassiveScanRequest.min_home_time" class="add-link hide-from-toc">4</h3></td>
            <td><code>min_home_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Minimum duration to spend on the home channel(s) between the dwell time on
each channel where a home channel corresponds to channels the device should
otherwise be present on while not scanning.</p>
</td>
        </tr>
</table>

### WlanSoftmacBaseUpdateWmmParametersRequest  {#WlanSoftmacBaseUpdateWmmParametersRequest data-text="WlanSoftmacBaseUpdateWmmParametersRequest"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=865)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBaseUpdateWmmParametersRequest.ac">
<td><h3 id="WlanSoftmacBaseUpdateWmmParametersRequest.ac" class="add-link hide-from-toc">1</h3></td>
            <td><code>ac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#WlanAccessCategory'>WlanAccessCategory</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBaseUpdateWmmParametersRequest.params">
<td><h3 id="WlanSoftmacBaseUpdateWmmParametersRequest.params" class="add-link hide-from-toc">2</h3></td>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.driver/'>fuchsia.wlan.driver</a>/<a class='link' href='../fuchsia.wlan.driver/#WlanWmmParameters'>WlanWmmParameters</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_StartActiveScan_Response  {#WlanSoftmacBase_StartActiveScan_Response data-text="WlanSoftmacBase_StartActiveScan_Response"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=838)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_StartActiveScan_Response.scan_id">
<td><h3 id="WlanSoftmacBase_StartActiveScan_Response.scan_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>scan_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_StartPassiveScan_Response  {#WlanSoftmacBase_StartPassiveScan_Response data-text="WlanSoftmacBase_StartPassiveScan_Response"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=819)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_StartPassiveScan_Response.scan_id">
<td><h3 id="WlanSoftmacBase_StartPassiveScan_Response.scan_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>scan_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacIfcBaseNotifyScanCompleteRequest  {#WlanSoftmacIfcBaseNotifyScanCompleteRequest data-text="WlanSoftmacIfcBaseNotifyScanCompleteRequest"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=364)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacIfcBaseNotifyScanCompleteRequest.status">
<td><h3 id="WlanSoftmacIfcBaseNotifyScanCompleteRequest.status" class="add-link hide-from-toc">1</h3></td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacIfcBaseNotifyScanCompleteRequest.scan_id">
<td><h3 id="WlanSoftmacIfcBaseNotifyScanCompleteRequest.scan_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>scan_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacQueryResponse  {#WlanSoftmacQueryResponse data-text="WlanSoftmacQueryResponse"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=142)*
<p>High-level information describing the state of a running softmac.
All fields in this response are required.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacQueryResponse.sta_addr">
<td><h3 id="WlanSoftmacQueryResponse.sta_addr" class="add-link hide-from-toc">1</h3></td>
            <td><code>sta_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>Station address.</p>
</td>
        </tr>
        <tr id="WlanSoftmacQueryResponse.mac_role">
<td><h3 id="WlanSoftmacQueryResponse.mac_role" class="add-link hide-from-toc">2</h3></td>
            <td><code>mac_role</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanMacRole'>WlanMacRole</a></code>
            </td>
            <td><p>MAC role</p>
</td>
        </tr>
        <tr id="WlanSoftmacQueryResponse.supported_phys">
<td><h3 id="WlanSoftmacQueryResponse.supported_phys" class="add-link hide-from-toc">3</h3></td>
            <td><code>supported_phys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#WlanPhyType'>WlanPhyType</a>&gt;:64</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="WlanSoftmacQueryResponse.hardware_capability">
<td><h3 id="WlanSoftmacQueryResponse.hardware_capability" class="add-link hide-from-toc">4</h3></td>
            <td><code>hardware_capability</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.driver/'>fuchsia.wlan.driver</a>/<a class='link' href='../fuchsia.wlan.driver/#WlanSoftmacHardwareCapability'>WlanSoftmacHardwareCapability</a></code>
            </td>
            <td><p>Bitmask indicating enabled WlanInfoHardwareCapability values. Values defined as fuchsia.wlan.driver.WlanSoftmacHardwareCapability</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="WlanSoftmacQueryResponse.band_caps">
<td><h3 id="WlanSoftmacQueryResponse.band_caps" class="add-link hide-from-toc">5</h3></td>
            <td><code>band_caps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WlanSoftmacBandCapability'>WlanSoftmacBandCapability</a>&gt;:16</code>
            </td>
            <td><p>Supported bands.</p>
</td>
        </tr>
        <tr id="WlanSoftmacQueryResponse.factory_addr">
<td><h3 id="WlanSoftmacQueryResponse.factory_addr" class="add-link hide-from-toc">6</h3></td>
            <td><code>factory_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The MAC address of the device as assigned in the factory.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### WlanSoftmacStartActiveScanRequest  {#WlanSoftmacStartActiveScanRequest data-text="WlanSoftmacStartActiveScanRequest"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=518)*
<p>Argument struct to be passed as the single argument to WlanSoftmac.StartActiveScan</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacStartActiveScanRequest.channels">
<td><h3 id="WlanSoftmacStartActiveScanRequest.channels" class="add-link hide-from-toc">1</h3></td>
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;uint8&gt;:256</code>
            </td>
            <td><p>List of channels to scan on. An empty list of channels will cause a
scan request to immediately return ZX_ERR_INVALID_ARGS.</p>
<p>Invalid channel numbers will be silently ignored. The validity of a channel
number depends on the current regulatory region, and a SoftMAC driver cannot
always determine the region setting. This is especially the case when
firmware changes the region setting dynamically.</p>
</td>
        </tr>
        <tr id="WlanSoftmacStartActiveScanRequest.ssids">
<td><h3 id="WlanSoftmacStartActiveScanRequest.ssids" class="add-link hide-from-toc">2</h3></td>
            <td><code>ssids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#CSsid'>CSsid</a>&gt;:84</code>
            </td>
            <td><p>List of SSIDs to scan for. For a list with a single SSID, the SSID will be placed in
the SSID element in the Probe Request frame. For a list with more than one SSID,
all SSIDs will be placed in an SSID List element in the Probe Request frame with the
first SSID in the list in the required SSID element. An empty list is the same as
specifying a list containing only the wildcard SSID.</p>
</td>
        </tr>
        <tr id="WlanSoftmacStartActiveScanRequest.mac_header">
<td><h3 id="WlanSoftmacStartActiveScanRequest.mac_header" class="add-link hide-from-toc">3</h3></td>
            <td><code>mac_header</code></td>
            <td>
                <code>vector&lt;uint8&gt;:28</code>
            </td>
            <td><p>Buffer containing a MAC header (as defined in IEEE Std 802.11-2016, 9.3.3.2) to
include in each Probe Request frame.</p>
</td>
        </tr>
        <tr id="WlanSoftmacStartActiveScanRequest.ies">
<td><h3 id="WlanSoftmacStartActiveScanRequest.ies" class="add-link hide-from-toc">4</h3></td>
            <td><code>ies</code></td>
            <td>
                <code>vector&lt;uint8&gt;:11454</code>
            </td>
            <td><p>Buffer containing IE bytes to include in each Probe Request frame.</p>
<p>The IEs specified must not result in a Probe Request MMPDU that exceed the
limits defined by IEEE Std 802.11-2016, 9.2.4.7. MMPDU limit constants can
be found in ieee80211. These limits are very large and will
likely not be exceeded by specifying the most common IEs found in
Probe Request frames.</p>
</td>
        </tr>
        <tr id="WlanSoftmacStartActiveScanRequest.min_channel_time">
<td><h3 id="WlanSoftmacStartActiveScanRequest.min_channel_time" class="add-link hide-from-toc">5</h3></td>
            <td><code>min_channel_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Minimum duration to spend on each channel during the scan.</p>
</td>
        </tr>
        <tr id="WlanSoftmacStartActiveScanRequest.max_channel_time">
<td><h3 id="WlanSoftmacStartActiveScanRequest.max_channel_time" class="add-link hide-from-toc">6</h3></td>
            <td><code>max_channel_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Maximum duration to spend on each channel during the scan.</p>
</td>
        </tr>
        <tr id="WlanSoftmacStartActiveScanRequest.min_home_time">
<td><h3 id="WlanSoftmacStartActiveScanRequest.min_home_time" class="add-link hide-from-toc">7</h3></td>
            <td><code>min_home_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Minimum duration to spend on the home channel(s) between the dwell time on each channel
where a home channel corresponds to channels the device should otherwise be present
on while not scanning.</p>
</td>
        </tr>
        <tr id="WlanSoftmacStartActiveScanRequest.min_probes_per_channel">
<td><h3 id="WlanSoftmacStartActiveScanRequest.min_probes_per_channel" class="add-link hide-from-toc">8</h3></td>
            <td><code>min_probes_per_channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Minimum number of Probe Request frames to transmit per channel visit during a scan.
The definition of a channel visit may differ between device drivers, but it is roughly
the interval of time spent on a specific channel during a scan.</p>
<p>Sending more than one Probe Request frame on a channel may increase the probability that
it is received in a noisy environment.</p>
</td>
        </tr>
        <tr id="WlanSoftmacStartActiveScanRequest.max_probes_per_channel">
<td><h3 id="WlanSoftmacStartActiveScanRequest.max_probes_per_channel" class="add-link hide-from-toc">9</h3></td>
            <td><code>max_probes_per_channel</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Maximum number of Probe Request frames to transmit per channel visit during a scan.
The definition of a channel visit may differ between device drivers, but it is roughly
the interval of time spent on a specific channel during a scan. Specifying 0 is invalid
since at least one Probe Request frame must be transmitted for an active scan.</p>
<p>Limiting the number of Probe Request frames sent on a channel reduces the time spent
transmitting frames, and thus increase the time spent receiving frames, while scanning.</p>
</td>
        </tr>
</table>

### WlanTxTransferRequest  {#WlanTxTransferRequest data-text="WlanTxTransferRequest"}


*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=466)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanTxTransferRequest.packet_address">
<td><h3 id="WlanTxTransferRequest.packet_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>packet_address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanTxTransferRequest.packet_size">
<td><h3 id="WlanTxTransferRequest.packet_size" class="add-link hide-from-toc">2</h3></td>
            <td><code>packet_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanTxTransferRequest.packet_info">
<td><h3 id="WlanTxTransferRequest.packet_info" class="add-link hide-from-toc">3</h3></td>
            <td><code>packet_info</code></td>
            <td>
                <code><a class='link' href='#WlanTxInfo'>WlanTxInfo</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanTxTransferRequest.async_id">
<td><h3 id="WlanTxTransferRequest.async_id" class="add-link hide-from-toc">4</h3></td>
            <td><code>async_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanTxTransferRequest.arena">
<td><h3 id="WlanTxTransferRequest.arena" class="add-link hide-from-toc">5</h3></td>
            <td><code>arena</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### EthernetRx_Transfer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#EthernetRx_Transfer_Result data-text="EthernetRx_Transfer_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=404)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="EthernetRx_Transfer_Result.response">
<td><h3 id="EthernetRx_Transfer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EthernetRx_Transfer_Response'>EthernetRx_Transfer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="EthernetRx_Transfer_Result.err">
<td><h3 id="EthernetRx_Transfer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### EthernetTx_Transfer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#EthernetTx_Transfer_Result data-text="EthernetTx_Transfer_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=434)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="EthernetTx_Transfer_Result.response">
<td><h3 id="EthernetTx_Transfer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EthernetTx_Transfer_Response'>EthernetTx_Transfer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="EthernetTx_Transfer_Result.err">
<td><h3 id="EthernetTx_Transfer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_CancelScan_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_CancelScan_Result data-text="WlanSoftmacBase_CancelScan_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=859)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_CancelScan_Result.response">
<td><h3 id="WlanSoftmacBase_CancelScan_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_CancelScan_Response'>WlanSoftmacBase_CancelScan_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_CancelScan_Result.err">
<td><h3 id="WlanSoftmacBase_CancelScan_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_ClearAssociation_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_ClearAssociation_Result data-text="WlanSoftmacBase_ClearAssociation_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=780)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_ClearAssociation_Result.response">
<td><h3 id="WlanSoftmacBase_ClearAssociation_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_ClearAssociation_Response'>WlanSoftmacBase_ClearAssociation_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_ClearAssociation_Result.err">
<td><h3 id="WlanSoftmacBase_ClearAssociation_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_DisableBeaconing_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_DisableBeaconing_Result data-text="WlanSoftmacBase_DisableBeaconing_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=748)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_DisableBeaconing_Result.response">
<td><h3 id="WlanSoftmacBase_DisableBeaconing_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_DisableBeaconing_Response'>WlanSoftmacBase_DisableBeaconing_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_DisableBeaconing_Result.err">
<td><h3 id="WlanSoftmacBase_DisableBeaconing_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_EnableBeaconing_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_EnableBeaconing_Result data-text="WlanSoftmacBase_EnableBeaconing_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=743)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_EnableBeaconing_Result.response">
<td><h3 id="WlanSoftmacBase_EnableBeaconing_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_EnableBeaconing_Response'>WlanSoftmacBase_EnableBeaconing_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_EnableBeaconing_Result.err">
<td><h3 id="WlanSoftmacBase_EnableBeaconing_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_InstallKey_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_InstallKey_Result data-text="WlanSoftmacBase_InstallKey_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=758)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_InstallKey_Result.response">
<td><h3 id="WlanSoftmacBase_InstallKey_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_InstallKey_Response'>WlanSoftmacBase_InstallKey_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_InstallKey_Result.err">
<td><h3 id="WlanSoftmacBase_InstallKey_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_JoinBss_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_JoinBss_Result data-text="WlanSoftmacBase_JoinBss_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=713)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_JoinBss_Result.response">
<td><h3 id="WlanSoftmacBase_JoinBss_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_JoinBss_Response'>WlanSoftmacBase_JoinBss_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_JoinBss_Result.err">
<td><h3 id="WlanSoftmacBase_JoinBss_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_NotifyAssociationComplete_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_NotifyAssociationComplete_Result data-text="WlanSoftmacBase_NotifyAssociationComplete_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=773)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_NotifyAssociationComplete_Result.response">
<td><h3 id="WlanSoftmacBase_NotifyAssociationComplete_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_NotifyAssociationComplete_Response'>WlanSoftmacBase_NotifyAssociationComplete_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_NotifyAssociationComplete_Result.err">
<td><h3 id="WlanSoftmacBase_NotifyAssociationComplete_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_QueryDiscoverySupport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_QueryDiscoverySupport_Result data-text="WlanSoftmacBase_QueryDiscoverySupport_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=653)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_QueryDiscoverySupport_Result.response">
<td><h3 id="WlanSoftmacBase_QueryDiscoverySupport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QueryDiscoverySupport_Response'>WlanSoftmacBase_QueryDiscoverySupport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_QueryDiscoverySupport_Result.err">
<td><h3 id="WlanSoftmacBase_QueryDiscoverySupport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_QueryMacSublayerSupport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_QueryMacSublayerSupport_Result data-text="WlanSoftmacBase_QueryMacSublayerSupport_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=666)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_QueryMacSublayerSupport_Result.response">
<td><h3 id="WlanSoftmacBase_QueryMacSublayerSupport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QueryMacSublayerSupport_Response'>WlanSoftmacBase_QueryMacSublayerSupport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_QueryMacSublayerSupport_Result.err">
<td><h3 id="WlanSoftmacBase_QueryMacSublayerSupport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_QuerySecuritySupport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_QuerySecuritySupport_Result data-text="WlanSoftmacBase_QuerySecuritySupport_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=674)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_QuerySecuritySupport_Result.response">
<td><h3 id="WlanSoftmacBase_QuerySecuritySupport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QuerySecuritySupport_Response'>WlanSoftmacBase_QuerySecuritySupport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_QuerySecuritySupport_Result.err">
<td><h3 id="WlanSoftmacBase_QuerySecuritySupport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_QuerySpectrumManagementSupport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_QuerySpectrumManagementSupport_Result data-text="WlanSoftmacBase_QuerySpectrumManagementSupport_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=683)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_QuerySpectrumManagementSupport_Result.response">
<td><h3 id="WlanSoftmacBase_QuerySpectrumManagementSupport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_QuerySpectrumManagementSupport_Response'>WlanSoftmacBase_QuerySpectrumManagementSupport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_QuerySpectrumManagementSupport_Result.err">
<td><h3 id="WlanSoftmacBase_QuerySpectrumManagementSupport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_Query_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_Query_Result data-text="WlanSoftmacBase_Query_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=646)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_Query_Result.response">
<td><h3 id="WlanSoftmacBase_Query_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacQueryResponse'>WlanSoftmacQueryResponse</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_Query_Result.err">
<td><h3 id="WlanSoftmacBase_Query_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_SetChannel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_SetChannel_Result data-text="WlanSoftmacBase_SetChannel_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=698)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_SetChannel_Result.response">
<td><h3 id="WlanSoftmacBase_SetChannel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_SetChannel_Response'>WlanSoftmacBase_SetChannel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_SetChannel_Result.err">
<td><h3 id="WlanSoftmacBase_SetChannel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_StartActiveScan_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_StartActiveScan_Result data-text="WlanSoftmacBase_StartActiveScan_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=838)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_StartActiveScan_Result.response">
<td><h3 id="WlanSoftmacBase_StartActiveScan_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_StartActiveScan_Response'>WlanSoftmacBase_StartActiveScan_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_StartActiveScan_Result.err">
<td><h3 id="WlanSoftmacBase_StartActiveScan_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_StartPassiveScan_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_StartPassiveScan_Result data-text="WlanSoftmacBase_StartPassiveScan_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=819)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_StartPassiveScan_Result.response">
<td><h3 id="WlanSoftmacBase_StartPassiveScan_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_StartPassiveScan_Response'>WlanSoftmacBase_StartPassiveScan_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_StartPassiveScan_Result.err">
<td><h3 id="WlanSoftmacBase_StartPassiveScan_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBase_UpdateWmmParameters_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmacBase_UpdateWmmParameters_Result data-text="WlanSoftmacBase_UpdateWmmParameters_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=868)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBase_UpdateWmmParameters_Result.response">
<td><h3 id="WlanSoftmacBase_UpdateWmmParameters_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBase_UpdateWmmParameters_Response'>WlanSoftmacBase_UpdateWmmParameters_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBase_UpdateWmmParameters_Result.err">
<td><h3 id="WlanSoftmacBase_UpdateWmmParameters_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmacBridge_Start_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanSoftmacBridge_Start_Result data-text="WlanSoftmacBridge_Start_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=929)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmacBridge_Start_Result.response">
<td><h3 id="WlanSoftmacBridge_Start_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmacBridge_Start_Response'>WlanSoftmacBridge_Start_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacBridge_Start_Result.err">
<td><h3 id="WlanSoftmacBridge_Start_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmac_QueueTx_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanSoftmac_QueueTx_Result data-text="WlanSoftmac_QueueTx_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=1015)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmac_QueueTx_Result.response">
<td><h3 id="WlanSoftmac_QueueTx_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmac_QueueTx_Response'>WlanSoftmac_QueueTx_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmac_QueueTx_Result.err">
<td><h3 id="WlanSoftmac_QueueTx_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanSoftmac_Start_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanSoftmac_Start_Result data-text="WlanSoftmac_Start_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=996)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanSoftmac_Start_Result.response">
<td><h3 id="WlanSoftmac_Start_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanSoftmac_Start_Response'>WlanSoftmac_Start_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanSoftmac_Start_Result.err">
<td><h3 id="WlanSoftmac_Start_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanTx_Transfer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanTx_Transfer_Result data-text="WlanTx_Transfer_Result"}
*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=472)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanTx_Transfer_Result.response">
<td><h3 id="WlanTx_Transfer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanTx_Transfer_Response'>WlanTx_Transfer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanTx_Transfer_Result.err">
<td><h3 id="WlanTx_Transfer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### WlanRxInfoFlags [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanRxInfoFlags data-text="WlanRxInfoFlags"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=187)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanRxInfoFlags.FCS_INVALID">
<td><h3 id="WlanRxInfoFlags.FCS_INVALID" class="add-link hide-from-toc">FCS_INVALID</h3></td>
            <td>1</td>
            <td><p>The FCS for the received frame was invalid.</p>
</td>
        </tr>
        <tr id="WlanRxInfoFlags.FRAME_BODY_PADDING_4">
<td><h3 id="WlanRxInfoFlags.FRAME_BODY_PADDING_4" class="add-link hide-from-toc">FRAME_BODY_PADDING_4</h3></td>
            <td>2</td>
            <td><p>Padding was added after the MAC header to align the frame body to 4 bytes.</p>
</td>
        </tr>
</table>

### WlanRxInfoValid [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanRxInfoValid data-text="WlanRxInfoValid"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=176)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanRxInfoValid.PHY">
<td><h3 id="WlanRxInfoValid.PHY" class="add-link hide-from-toc">PHY</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="WlanRxInfoValid.DATA_RATE">
<td><h3 id="WlanRxInfoValid.DATA_RATE" class="add-link hide-from-toc">DATA_RATE</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="WlanRxInfoValid.CHAN_WIDTH">
<td><h3 id="WlanRxInfoValid.CHAN_WIDTH" class="add-link hide-from-toc">CHAN_WIDTH</h3></td>
            <td>4</td>
            <td></td>
        </tr>
        <tr id="WlanRxInfoValid.MCS">
<td><h3 id="WlanRxInfoValid.MCS" class="add-link hide-from-toc">MCS</h3></td>
            <td>8</td>
            <td></td>
        </tr>
        <tr id="WlanRxInfoValid.RSSI">
<td><h3 id="WlanRxInfoValid.RSSI" class="add-link hide-from-toc">RSSI</h3></td>
            <td>16</td>
            <td></td>
        </tr>
        <tr id="WlanRxInfoValid.SNR">
<td><h3 id="WlanRxInfoValid.SNR" class="add-link hide-from-toc">SNR</h3></td>
            <td>32</td>
            <td></td>
        </tr>
</table>

### WlanTxInfoFlags [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanTxInfoFlags data-text="WlanTxInfoFlags"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=228)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanTxInfoFlags.PROTECTED">
<td><h3 id="WlanTxInfoFlags.PROTECTED" class="add-link hide-from-toc">PROTECTED</h3></td>
            <td>1</td>
            <td><p>Indicate this packet should be protected.</p>
</td>
        </tr>
        <tr id="WlanTxInfoFlags.FAVOR_RELIABILITY">
<td><h3 id="WlanTxInfoFlags.FAVOR_RELIABILITY" class="add-link hide-from-toc">FAVOR_RELIABILITY</h3></td>
            <td>2</td>
            <td><p>For rate control: indicate an important data frame, such as EAPOL, which should be sent
<em>reliably</em> rather than fast, and is exempt from rate probing</p>
</td>
        </tr>
        <tr id="WlanTxInfoFlags.QOS">
<td><h3 id="WlanTxInfoFlags.QOS" class="add-link hide-from-toc">QOS</h3></td>
            <td>4</td>
            <td><p>Indicate that this packet should be sent out with QoS header when possible (11n+).</p>
</td>
        </tr>
</table>

### WlanTxInfoValid [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanTxInfoValid data-text="WlanTxInfoValid"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=240)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanTxInfoValid.DATA_RATE">
<td><h3 id="WlanTxInfoValid.DATA_RATE" class="add-link hide-from-toc">DATA_RATE</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="WlanTxInfoValid.TX_VECTOR_IDX">
<td><h3 id="WlanTxInfoValid.TX_VECTOR_IDX" class="add-link hide-from-toc">TX_VECTOR_IDX</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="WlanTxInfoValid.PHY">
<td><h3 id="WlanTxInfoValid.PHY" class="add-link hide-from-toc">PHY</h3></td>
            <td>4</td>
            <td></td>
        </tr>
        <tr id="WlanTxInfoValid.CHANNEL_BANDWIDTH">
<td><h3 id="WlanTxInfoValid.CHANNEL_BANDWIDTH" class="add-link hide-from-toc">CHANNEL_BANDWIDTH</h3></td>
            <td>8</td>
            <td></td>
        </tr>
        <tr id="WlanTxInfoValid.MCS">
<td><h3 id="WlanTxInfoValid.MCS" class="add-link hide-from-toc">MCS</h3></td>
            <td>16</td>
            <td></td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="WLAN_MAC_MAX_RATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=580">WLAN_MAC_MAX_RATES</a></td>
                <td>
                    <code>263</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>
</td>
        </tr>
        <tr id="WLAN_TX_RESULT_MAX_ENTRY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/tx.fidl;l=11">WLAN_TX_RESULT_MAX_ENTRY</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="WLAN_TX_VECTOR_IDX_INVALID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/tx.fidl;l=9">WLAN_TX_VECTOR_IDX_INVALID</a></td>
                <td>
                    <code>0</code>
                </td>
                <td><code>uint16</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.wlan.softmac/softmac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=1227)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="wlan_softmac">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.softmac/softmac.fidl;l=1228">wlan_softmac</a></td>
            <td>
                <code>fuchsia.wlan.softmac/WlanSoftmac</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
