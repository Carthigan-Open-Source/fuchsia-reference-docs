<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.dci

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## UsbDci {#UsbDci}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=88)*
<p>Protocol implemented by the USB Device Controller Interface (DCI) hardware driver.</p>
<p>Used by the USB peripheral controller driver (<code>usb-peripheral</code>) to control the hardware
controller's state and configure physical endpoints.</p>


### AllocEndpoint {#UsbDci.AllocEndpoint}

<p>Request the DCI driver to allocate a physical endpoint.</p>
<p>This is used by the peripheral manager to dynamically allocate a physical endpoint matching
the requested <code>direction</code>, <code>endpoint_type</code>, and <code>max_packet_size</code> specified in
<a class='link' href='#EndpointAllocationRequest'>EndpointAllocationRequest</a>. This method must only be called if <code>GetHardwareInfo</code> reported
<code>supports_dynamic_ep_sizing</code> as true.</p>
<p>The allocation is atomic. If the DCI driver cannot satisfy the request, it returns an error
and no hardware state is modified.</p>
<p>Closing the <code>UsbDci</code> channel automatically frees all endpoints allocated through it.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_IO_NOT_PRESENT</code> if the DCI controller is not ready to take allocation requests
(for example, in controller drivers that update hardware registers during allocation,
if underlying hardware conditions such as power, clocks, reset, or MMIO accessibility
prevent register access).</li>
<li><code>ZX_ERR_NO_RESOURCES</code> if no physical endpoints matching the request are available.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code> if the DCI driver does not support dynamic endpoint allocation.</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.AllocEndpoint_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#EndpointAllocationRequest'>EndpointAllocationRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#UsbDci.AllocEndpoint_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_AllocEndpoint_Result'>UsbDci_AllocEndpoint_Result</a></code>
            </td>
        </tr>
</table>

### CancelAll {#UsbDci.CancelAll}

<p>Cancel all pending transactions for the given endpoint.</p>
<p>All cancelled transactions are completed with <code>ZX_ERR_IO_REFUSED</code> to distinguish
control-plane aborts from explicit client-initiated cancellation via
<a class='link' href='../fuchsia.hardware.usb.endpoint/'>fuchsia.hardware.usb.endpoint</a>/<a class='link' href='../fuchsia.hardware.usb.endpoint/#Endpoint.CancelAll'>Endpoint.CancelAll</a> (which completes with
<code>ZX_ERR_CANCELED</code>); see <a class='link' href='../fuchsia.hardware.usb.endpoint/'>fuchsia.hardware.usb.endpoint</a>/<a class='link' href='../fuchsia.hardware.usb.endpoint/#Completion.status'>Completion.status</a>.</p>
<p>Must only be called for active/configured endpoints. Calling this when there are no pending
transfers is a no-op.</p>
<p>This method replies after hardware FIFOs are flushed and all requests are cancelled.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code> if the endpoint address is invalid.</li>
<li><code>ZX_ERR_IO_NOT_PRESENT</code> if the controller is powered off or disconnecting.</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.CancelAll_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#UsbDci.CancelAll_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_CancelAll_Result'>UsbDci_CancelAll_Result</a></code>
            </td>
        </tr>
</table>

### ConfigureEndpoint {#UsbDci.ConfigureEndpoint}

<p>Configure an endpoint with the given configuration parameters.</p>
<p>See usb20 9.6.6 (Standard Endpoint Descriptor).</p>
<p>Typically called in response to host <code>SET_CONFIGURATION</code> or <code>SET_INTERFACE</code> control
requests routed via <code>Control</code>.</p>
<p>Calling this for an already configured endpoint reconfigures it.</p>
<p>This method replies after hardware registers for the physical endpoint (direction, type,
packet size) have been updated and the endpoint is enabled.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code> if the endpoint address or type is invalid (e.g. EP0).</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code> if the endpoint type (e.g. Isochronous) is not supported.</li>
<li><code>ZX_ERR_NO_RESOURCES</code> if there are insufficient hardware resources (e.g. TX FIFO
space).</li>
<li><code>ZX_ERR_IO_NOT_PRESENT</code> if the controller is powered off.</li>
<li><code>ZX_ERR_BAD_STATE</code> if the controller is stopped or interface is not bound.</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.ConfigureEndpoint_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ep_descriptor</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbEndpointDescriptor'>UsbEndpointDescriptor</a></code>
            </td>
        </tr>
        <tr>
            <td><code>ss_comp_descriptor</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSsEpCompDescriptor'>UsbSsEpCompDescriptor</a></code>
            </td>
        </tr>
</table>


#### Response {#UsbDci.ConfigureEndpoint_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_ConfigureEndpoint_Result'>UsbDci_ConfigureEndpoint_Result</a></code>
            </td>
        </tr>
</table>

### ConnectToEndpoint {#UsbDci.ConnectToEndpoint}

<p>Connect to an endpoint.</p>
<p>Must only be called after <code>SetInterface</code> has successfully bound a callback interface.
Typically called before <code>StartController</code> to prepare endpoints for configuration, or during
operation when new interfaces/endpoints are configured.</p>
<p>If the client closes its end of the <code>ep</code> channel, the DCI server must automatically release
and unbind the physical endpoint, abort any pending transfers without sending completion
events, and allow subsequent <code>ConnectToEndpoint</code> calls to succeed.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_NOT_FOUND</code> if endpoint address does not exist on the controller.</li>
<li><code>ZX_ERR_ALREADY_BOUND</code> if the endpoint is already connected to another active
channel.</li>
<li><code>ZX_ERR_BAD_STATE</code> if called before <code>SetInterface</code>.</li>
<li><code>ZX_ERR_CANCELED</code> if canceled by a concurrent <code>DisconnectEndpoint</code> or driver teardown
while waiting for hardware idle.</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.ConnectToEndpoint_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ep_addr</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
        <tr>
            <td><code>ep</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.hardware.usb.endpoint/'>fuchsia.hardware.usb.endpoint</a>/<a class='link' href='../fuchsia.hardware.usb.endpoint/#Endpoint'>Endpoint</a></code>
            </td>
        </tr>
</table>


#### Response {#UsbDci.ConnectToEndpoint_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_ConnectToEndpoint_Result'>UsbDci_ConnectToEndpoint_Result</a></code>
            </td>
        </tr>
</table>

### DisableEndpoint {#UsbDci.DisableEndpoint}

<p>Disable the given endpoint.</p>
<p>Must only be called for endpoints that have been previously configured. Calling this when
the endpoint is already disabled is a no-op.</p>
<p>This method replies after hardware has disabled the endpoint and rejected any further host
tokens on it. All pending transfers on the endpoint are cancelled, sending completion events
with <code>ZX_ERR_IO_NOT_PRESENT</code> (see <a class='link' href='../fuchsia.hardware.usb.endpoint/'>fuchsia.hardware.usb.endpoint</a>/<a class='link' href='../fuchsia.hardware.usb.endpoint/#Completion.status'>Completion.status</a>).</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code> if the endpoint address is invalid.</li>
<li><code>ZX_ERR_BAD_STATE</code> if the controller is stopped.</li>
<li><code>ZX_ERR_IO_NOT_PRESENT</code> if the controller is powered off or disconnecting.</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.DisableEndpoint_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#UsbDci.DisableEndpoint_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_DisableEndpoint_Result'>UsbDci_DisableEndpoint_Result</a></code>
            </td>
        </tr>
</table>

### DisconnectEndpoint {#UsbDci.DisconnectEndpoint}

<p>Disconnect any active <a class='link' href='../fuchsia.hardware.usb.endpoint/'>fuchsia.hardware.usb.endpoint</a>/<a class='link' href='../fuchsia.hardware.usb.endpoint/#Endpoint'>Endpoint</a> channel bound to
<code>ep_address</code>, cancel and drain in-flight DMA transfers, and unpin deferred VMOs
once the endpoint is idle.</p>
<p>Any active <code>Endpoint</code> channel is closed with a <code>ZX_ERR_CANCELED</code> epitaph without
guaranteeing delivery of final <code>OnCompletion</code> events for canceled in-flight transfers.
Clients must treat channel closure as canceling all outstanding requests.</p>
<p>Returns <code>ZX_OK</code> if no endpoint channel is currently bound (idempotent), once any
in-flight transfer cancellation has drained. If hardware fails to halt or DMA quiescence
is uncertain, <code>DisconnectEndpoint</code> still closes the channel and returns <code>ZX_OK</code> while
keeping deferred VMOs pinned until the next controller reset or power-down.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code> if <code>ep_address</code> is not a valid user endpoint address.</li>
<li><code>ZX_ERR_CANCELED</code> if the driver stops while waiting for hardware idle.</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.DisconnectEndpoint_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#UsbDci.DisconnectEndpoint_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_DisconnectEndpoint_Result'>UsbDci_DisconnectEndpoint_Result</a></code>
            </td>
        </tr>
</table>

### EndpointClearStall {#UsbDci.EndpointClearStall}

<p>Clear stall condition for the given endpoint.</p>
<p>See usb20 8.5.3.4 (Stall Handshakes) / 9.4.5 (Clear Feature).</p>
<p>Must only be called for endpoints that have been configured via <code>ConfigureEndpoint</code> and
have not been disabled. Calling this on an endpoint that is not stalled is a no-op.</p>
<p>When the endpoint is stalled, any pre-halt active transfers are aborted and completed with
<code>ZX_ERR_IO_REFUSED</code> (see <a class='link' href='../fuchsia.hardware.usb.endpoint/'>fuchsia.hardware.usb.endpoint</a>/<a class='link' href='../fuchsia.hardware.usb.endpoint/#Completion.status'>Completion.status</a>) before the
hardware stall is cleared and the data toggle bit is reset to <code>DATA0</code> (as required by
USB 2.0 Section 9.4.5). Requests parked while stalled are preserved and start after the
stall is cleared.</p>
<p>This method replies after any pre-halt active transfers have ended, the hardware stall is
cleared, and the data toggle is reset.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code> if the endpoint address is invalid or not active.</li>
<li><code>ZX_ERR_BAD_STATE</code> if the controller is stopped.</li>
<li><code>ZX_ERR_IO_NOT_PRESENT</code> if the controller is powered off or disconnecting.</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.EndpointClearStall_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#UsbDci.EndpointClearStall_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_EndpointClearStall_Result'>UsbDci_EndpointClearStall_Result</a></code>
            </td>
        </tr>
</table>

### EndpointSetStall {#UsbDci.EndpointSetStall}

<p>Set stall condition (<code>HALT</code> feature) for the given endpoint.</p>
<p>See usb20 8.5.3.4 (Stall Handshakes).</p>
<p>Must only be called for endpoints that have been configured via <code>ConfigureEndpoint</code> and
have not been disabled. Calling this on an already stalled endpoint is a no-op.</p>
<p>This method replies synchronously after hardware has been configured to return <code>STALL</code>
handshakes. In-flight transfers remain held while stalled and new requests submitted via
<a class='link' href='../fuchsia.hardware.usb.endpoint/'>fuchsia.hardware.usb.endpoint</a>/<a class='link' href='../fuchsia.hardware.usb.endpoint/#Endpoint.QueueRequests'>Endpoint.QueueRequests</a> are parked rather than failed;
pre-halt active transfers are aborted on <a class='link' href='#EndpointClearStall'>EndpointClearStall</a>. Note that setting stall
does not modify the endpoint's data toggle bit.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code> if the endpoint address is invalid or not active.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code> if stall is not supported for this endpoint.</li>
<li><code>ZX_ERR_BAD_STATE</code> if the controller is stopped.</li>
<li><code>ZX_ERR_IO_NOT_PRESENT</code> if the controller is powered off or disconnecting.</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.EndpointSetStall_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#UsbDci.EndpointSetStall_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_EndpointSetStall_Result'>UsbDci_EndpointSetStall_Result</a></code>
            </td>
        </tr>
</table>

### FreeEndpoint {#UsbDci.FreeEndpoint}

<p>Free a previously dynamically allocated endpoint.</p>
<p>Release the physical endpoint back to the DCI driver's pool. The endpoint must be disabled
via <code>DisableEndpoint</code> before calling this method.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_IO_NOT_PRESENT</code> if the DCI controller is not ready or accessible to process
deallocation requests.</li>
<li><code>ZX_ERR_NOT_FOUND</code> if the endpoint was not dynamically allocated.</li>
<li><code>ZX_ERR_BAD_STATE</code> if the endpoint is still active or enabled.</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.FreeEndpoint_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#UsbDci.FreeEndpoint_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_FreeEndpoint_Result'>UsbDci_FreeEndpoint_Result</a></code>
            </td>
        </tr>
</table>

### GetHardwareInfo {#UsbDci.GetHardwareInfo}

<p>Query the DCI driver for hardware-specific endpoint limits.</p>
<p>This method retrieves the static endpoint configuration and capabilities of the DCI
controller. It is typically called once by the peripheral manager during startup.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_IO_NOT_PRESENT</code> if the DCI controller is not ready or accessible to handle
hardware queries (for example, if underlying hardware conditions such as power, clock
or reset states prevent safe register access).</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code> if the DCI driver does not support hardware queries (legacy
drivers).</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.GetHardwareInfo_Request}

&lt;EMPTY&gt;


#### Response {#UsbDci.GetHardwareInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_GetHardwareInfo_Result'>UsbDci_GetHardwareInfo_Result</a></code>
            </td>
        </tr>
</table>

### SetInterface {#UsbDci.SetInterface}

<p>Bind to the callback interface (<code>UsbDciInterface</code>) implemented by <code>usb-peripheral</code>.</p>
<p>The controller uses this channel to dispatch control transfers and connection events.</p>
<p>Must be called before <code>StartController</code>.</p>
<p>If the client closes its end of the <code>interface</code> channel, the DCI server must automatically
stop the controller if it is running (performing soft disconnect from host if connected),
disable all endpoints, and abort any pending requests, sending completion events with
<code>ZX_ERR_IO_NOT_PRESENT</code> (see <a class='link' href='../fuchsia.hardware.usb.endpoint/'>fuchsia.hardware.usb.endpoint</a>/<a class='link' href='../fuchsia.hardware.usb.endpoint/#Completion.status'>Completion.status</a>).</p>
<p>The DCI driver may call methods on <code>UsbDciInterface</code> at any point after <code>StartController</code> is
called, up until <code>StopController</code> completes. It does not call <code>UsbDciInterface</code> methods
synchronously while handling a <code>UsbDci</code> request.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code> if the interface handle is invalid.</li>
<li><code>ZX_ERR_ALREADY_BOUND</code> if a callback interface is already bound.</li>
<li><code>ZX_ERR_BAD_STATE</code> if called while the controller is already running.</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.SetInterface_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>interface</code></td>
            <td>
                <code>client_end:<a class='link' href='#UsbDciInterface'>UsbDciInterface</a></code>
            </td>
        </tr>
</table>


#### Response {#UsbDci.SetInterface_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_SetInterface_Result'>UsbDci_SetInterface_Result</a></code>
            </td>
        </tr>
</table>

### StartController {#UsbDci.StartController}

<p>Start running in peripheral mode.</p>
<p>Connect the device to the USB host. Called by <code>usb-peripheral</code> once all function drivers
have bound to their interfaces and are ready to receive host traffic.</p>
<p>Must only be called after <code>SetInterface</code> has successfully bound a callback interface.</p>
<p>Calling this when the controller is already running is a no-op and returns <code>ZX_OK</code>.</p>
<p>This method replies after hardware registers are initialized and the physical D+ pull-up is
asserted. It does not wait for bus enumeration or configuration from the host to complete.</p>
<p>After this replies successfully, the controller may begin calling <code>SetConnected</code> and
<code>SetSpeed</code> on the bound <code>UsbDciInterface</code> as physical bus state changes.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_BAD_STATE</code> if called before <code>SetInterface</code> has bound a callback.</li>
<li><code>ZX_ERR_IO</code> if hardware initialization fails due to a hardware error.</li>
<li><code>ZX_ERR_IO_NOT_PRESENT</code> if the controller hardware is not present or powered off.</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.StartController_Request}

&lt;EMPTY&gt;


#### Response {#UsbDci.StartController_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_StartController_Result'>UsbDci_StartController_Result</a></code>
            </td>
        </tr>
</table>

### StopController {#UsbDci.StopController}

<p>Stop running in peripheral mode.</p>
<p>Disconnect the device from the host (soft disconnect). Must only be called after
<code>SetInterface</code> has successfully bound a callback interface.</p>
<p>Calling this when the controller is already stopped is a no-op and returns <code>ZX_OK</code>.</p>
<p>This method replies after physical disconnection has been completed (the pull-up is
deasserted) and endpoints are disabled in hardware.</p>
<p>This triggers an asynchronous <code>UsbDciInterface::SetConnected(false)</code> event.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_IO</code> if the hardware fails to stop or reset.</li>
</ul>
</li>
</ul>



#### Request {#UsbDci.StopController_Request}

&lt;EMPTY&gt;


#### Response {#UsbDci.StopController_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDci_StopController_Result'>UsbDci_StopController_Result</a></code>
            </td>
        </tr>
</table>

## UsbDciInterface {#UsbDciInterface}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=358)*
<p>Interface for parent (typically DCI driver) to call into its child (currently <code>usb-peripheral</code>
driver). Use <a class='link' href='#UsbDci.SetInterface'>UsbDci.SetInterface</a> to bind the client end in the parent driver.</p>


### Control {#UsbDciInterface.Control}

<p>Dispatch a control transaction (EP0 SETUP transfer).</p>
<p>See usb20 8.5.3 (Control Transfers) and 9.6 (Standard Device Requests).</p>
<p>Only called by DCI while the controller is running, after a SETUP packet is received on EP0.</p>
<p>This method replies after the peripheral controller or the target function driver has
processed the request.</p>
<p>To comply with USB 2.0 Section 9.2.6 (Request Processing Timing), the peripheral driver must
process and reply to requests without a data stage (and <code>SET_ADDRESS</code>) within 50 ms. For
requests with a data stage, it must reply (beginning the data stage) within 500 ms. Both
drivers must process these requests within these limits to prevent host-side timeouts and
enumeration failures.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_NOT_SUPPORTED</code> if the request is not recognized.</li>
<li><code>ZX_ERR_BAD_STATE</code> if called while the controller is stopped or interface is not
bound.
Note: For any error returned by this method, the DCI driver stalls EP0 with a <code>STALL</code>
handshake to signal the failure to the USB host.</li>
</ul>
</li>
</ul>



#### Request {#UsbDciInterface.Control_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>setup</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSetup'>UsbSetup</a></code>
            </td>
        </tr>
        <tr>
            <td><code>write</code></td>
            <td>
                <code>vector&lt;uint8&gt;:65508</code>
            </td>
        </tr>
</table>


#### Response {#UsbDciInterface.Control_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDciInterface_Control_Result'>UsbDciInterface_Control_Result</a></code>
            </td>
        </tr>
</table>

### SetConnected {#UsbDciInterface.SetConnected}

<p>Inform driver of current port connection state (physical cable plug in/out).</p>
<p>Called by DCI while the controller is running, when a physical connection change is
detected.</p>
<p>If <code>is_connected</code> is false, it transitions <code>usb-peripheral</code> to an unconfigured state. This
results in <code>DisableEndpoint</code> calls to <code>UsbDci</code> (along with any function-driver
<a class='link' href='../fuchsia.hardware.usb.endpoint/'>fuchsia.hardware.usb.endpoint</a>/<a class='link' href='../fuchsia.hardware.usb.endpoint/#Endpoint.CancelAll'>Endpoint.CancelAll</a> calls).</p>
<ul>
<li>error:
<ul>
<li>Any error status indicates the peripheral driver failed to process the event. The DCI
driver typically logs these errors but takes no further action.</li>
</ul>
</li>
</ul>



#### Request {#UsbDciInterface.SetConnected_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>is_connected</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#UsbDciInterface.SetConnected_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDciInterface_SetConnected_Result'>UsbDciInterface_SetConnected_Result</a></code>
            </td>
        </tr>
</table>

### SetSpeed {#UsbDciInterface.SetSpeed}

<p>Inform driver of current bus speed negotiated with the host.</p>
<p>Called by DCI while the controller is running, after physical connection is established
(<code>SetConnected(true)</code>), before routing control requests.</p>
<p>Record the speed to be used during subsequent descriptor validation and endpoint resource
allocation.</p>
<ul>
<li>error:
<ul>
<li>Any error status indicates the peripheral driver failed to process the event. The DCI
driver typically logs these errors but takes no further action.</li>
</ul>
</li>
</ul>



#### Request {#UsbDciInterface.SetSpeed_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>speed</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSpeed'>UsbSpeed</a></code>
            </td>
        </tr>
</table>


#### Response {#UsbDciInterface.SetSpeed_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbDciInterface_SetSpeed_Result'>UsbDciInterface_SetSpeed_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### UsbDciInterface_Control_Response  {#UsbDciInterface_Control_Response data-text="UsbDciInterface_Control_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=383)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbDciInterface_Control_Response.read">
            <td><code>read</code></td>
            <td>
                <code>vector&lt;uint8&gt;:65508</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbDciInterface_SetConnected_Response  {#UsbDciInterface_SetConnected_Response data-text="UsbDciInterface_SetConnected_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=401)*

&lt;EMPTY&gt;

### UsbDciInterface_SetSpeed_Response  {#UsbDciInterface_SetSpeed_Response data-text="UsbDciInterface_SetSpeed_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=416)*

&lt;EMPTY&gt;

### UsbDci_AllocEndpoint_Response  {#UsbDci_AllocEndpoint_Response data-text="UsbDci_AllocEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=334)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbDci_AllocEndpoint_Response.ep_address">
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbDci_CancelAll_Response  {#UsbDci_CancelAll_Response data-text="UsbDci_CancelAll_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=298)*

&lt;EMPTY&gt;

### UsbDci_ConfigureEndpoint_Response  {#UsbDci_ConfigureEndpoint_Response data-text="UsbDci_ConfigureEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=213)*

&lt;EMPTY&gt;

### UsbDci_ConnectToEndpoint_Response  {#UsbDci_ConnectToEndpoint_Response data-text="UsbDci_ConnectToEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=109)*

&lt;EMPTY&gt;

### UsbDci_DisableEndpoint_Response  {#UsbDci_DisableEndpoint_Response data-text="UsbDci_DisableEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=230)*

&lt;EMPTY&gt;

### UsbDci_DisconnectEndpoint_Response  {#UsbDci_DisconnectEndpoint_Response data-text="UsbDci_DisconnectEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=129)*

&lt;EMPTY&gt;

### UsbDci_EndpointClearStall_Response  {#UsbDci_EndpointClearStall_Response data-text="UsbDci_EndpointClearStall_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=279)*

&lt;EMPTY&gt;

### UsbDci_EndpointSetStall_Response  {#UsbDci_EndpointSetStall_Response data-text="UsbDci_EndpointSetStall_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=252)*

&lt;EMPTY&gt;

### UsbDci_FreeEndpoint_Response  {#UsbDci_FreeEndpoint_Response data-text="UsbDci_FreeEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=350)*

&lt;EMPTY&gt;

### UsbDci_GetHardwareInfo_Response  {#UsbDci_GetHardwareInfo_Response data-text="UsbDci_GetHardwareInfo_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=311)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbDci_GetHardwareInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#DciHardwareInfo'>DciHardwareInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbDci_SetInterface_Response  {#UsbDci_SetInterface_Response data-text="UsbDci_SetInterface_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=152)*

&lt;EMPTY&gt;

### UsbDci_StartController_Response  {#UsbDci_StartController_Response data-text="UsbDci_StartController_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=173)*

&lt;EMPTY&gt;

### UsbDci_StopController_Response  {#UsbDci_StopController_Response data-text="UsbDci_StopController_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=189)*

&lt;EMPTY&gt;



## **TABLES**

### DciHardwareInfo  {#DciHardwareInfo data-text="DciHardwareInfo"}


*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=49)*
<p>Overall hardware capability summary of the DCI controller.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DciHardwareInfo.endpoints">
<td><h3 id="DciHardwareInfo.endpoints" class="add-link hide-from-toc">1</h3></td>
            <td><code>endpoints</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EndpointInfo'>EndpointInfo</a>&gt;:32</code>
            </td>
            <td><p>List of physical endpoint capabilities supported by the controller.</p>
<p>Required if <code>supports_dynamic_ep_sizing</code> is false.</p>
</td>
        </tr>
        <tr id="DciHardwareInfo.supports_dynamic_ep_sizing">
<td><h3 id="DciHardwareInfo.supports_dynamic_ep_sizing" class="add-link hide-from-toc">2</h3></td>
            <td><code>supports_dynamic_ep_sizing</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, usb-peripheral must use <a class='link' href='#UsbDci.AllocEndpoint'>UsbDci.AllocEndpoint</a>.</p>
<p>Optional. Interpreted as false if absent.</p>
</td>
        </tr>
</table>

### EndpointAllocationRequest  {#EndpointAllocationRequest data-text="EndpointAllocationRequest"}


*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=62)*
<p>Request parameters when dynamically allocating a physical endpoint from the DCI driver.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EndpointAllocationRequest.direction">
<td><h3 id="EndpointAllocationRequest.direction" class="add-link hide-from-toc">1</h3></td>
            <td><code>direction</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#EndpointDirection'>EndpointDirection</a></code>
            </td>
            <td><p>The required direction of the endpoint (<code>IN</code> or <code>OUT</code>).</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="EndpointAllocationRequest.endpoint_type">
<td><h3 id="EndpointAllocationRequest.endpoint_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>endpoint_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#EndpointType'>EndpointType</a></code>
            </td>
            <td><p>The transfer type required for this endpoint (<code>BULK</code>, <code>CONTROL</code>,
<code>ISOCHRONOUS</code>, or <code>INTERRUPT</code>).</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="EndpointAllocationRequest.max_packet_size">
<td><h3 id="EndpointAllocationRequest.max_packet_size" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_packet_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The maximum packet size required by this endpoint in bytes.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### EndpointInfo  {#EndpointInfo data-text="EndpointInfo"}


*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=34)*
<p>Static configuration and supported types for a physical endpoint.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EndpointInfo.ep_address">
<td><h3 id="EndpointInfo.ep_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The endpoint address, as defined in USB 2.0 specification section 9.6.6.
e.g., 0x81 (IN 1), 0x02 (OUT 2).</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="EndpointInfo.supported_types">
<td><h3 id="EndpointInfo.supported_types" class="add-link hide-from-toc">2</h3></td>
            <td><code>supported_types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedEndpointInfo'>SupportedEndpointInfo</a>&gt;:4</code>
            </td>
            <td><p>The transfer types supported by this physical endpoint, along with any
type-specific hardware limits.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### SupportedEndpointInfo  {#SupportedEndpointInfo data-text="SupportedEndpointInfo"}


*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=15)*
<p>Hardware capability and limit information for a specific endpoint transfer type.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SupportedEndpointInfo.endpoint_type">
<td><h3 id="SupportedEndpointInfo.endpoint_type" class="add-link hide-from-toc">1</h3></td>
            <td><code>endpoint_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#EndpointType'>EndpointType</a></code>
            </td>
            <td><p>The transfer type supported (<code>BULK</code>, <code>CONTROL</code>, <code>ISOCHRONOUS</code>, or <code>INTERRUPT</code>).</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="SupportedEndpointInfo.max_packet_size_limit">
<td><h3 id="SupportedEndpointInfo.max_packet_size_limit" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_packet_size_limit</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The maximum packet size supported for this transfer type in bytes.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="SupportedEndpointInfo.min_lead_time">
<td><h3 id="SupportedEndpointInfo.min_lead_time" class="add-link hide-from-toc">3</h3></td>
            <td><code>min_lead_time</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>For isochronous endpoints: minimum lead time required in number of transfers.</p>
<p>Optional even when <code>endpoint_type</code> is <code>ISOCHRONOUS</code>. Interpreted as 0
(no additional lead time required) if absent.</p>
</td>
        </tr>
</table>


## **UNIONS**

### UsbDciInterface_Control_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDciInterface_Control_Result data-text="UsbDciInterface_Control_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=383)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDciInterface_Control_Result.response">
<td><h3 id="UsbDciInterface_Control_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDciInterface_Control_Response'>UsbDciInterface_Control_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDciInterface_Control_Result.err">
<td><h3 id="UsbDciInterface_Control_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDciInterface_Control_Result.framework_err">
<td><h3 id="UsbDciInterface_Control_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDciInterface_SetConnected_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDciInterface_SetConnected_Result data-text="UsbDciInterface_SetConnected_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=401)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDciInterface_SetConnected_Result.response">
<td><h3 id="UsbDciInterface_SetConnected_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDciInterface_SetConnected_Response'>UsbDciInterface_SetConnected_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDciInterface_SetConnected_Result.err">
<td><h3 id="UsbDciInterface_SetConnected_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDciInterface_SetConnected_Result.framework_err">
<td><h3 id="UsbDciInterface_SetConnected_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDciInterface_SetSpeed_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDciInterface_SetSpeed_Result data-text="UsbDciInterface_SetSpeed_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=416)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDciInterface_SetSpeed_Result.response">
<td><h3 id="UsbDciInterface_SetSpeed_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDciInterface_SetSpeed_Response'>UsbDciInterface_SetSpeed_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDciInterface_SetSpeed_Result.err">
<td><h3 id="UsbDciInterface_SetSpeed_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDciInterface_SetSpeed_Result.framework_err">
<td><h3 id="UsbDciInterface_SetSpeed_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_AllocEndpoint_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_AllocEndpoint_Result data-text="UsbDci_AllocEndpoint_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=334)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_AllocEndpoint_Result.response">
<td><h3 id="UsbDci_AllocEndpoint_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_AllocEndpoint_Response'>UsbDci_AllocEndpoint_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_AllocEndpoint_Result.err">
<td><h3 id="UsbDci_AllocEndpoint_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_AllocEndpoint_Result.framework_err">
<td><h3 id="UsbDci_AllocEndpoint_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_CancelAll_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_CancelAll_Result data-text="UsbDci_CancelAll_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=298)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_CancelAll_Result.response">
<td><h3 id="UsbDci_CancelAll_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_CancelAll_Response'>UsbDci_CancelAll_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_CancelAll_Result.err">
<td><h3 id="UsbDci_CancelAll_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_CancelAll_Result.framework_err">
<td><h3 id="UsbDci_CancelAll_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_ConfigureEndpoint_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_ConfigureEndpoint_Result data-text="UsbDci_ConfigureEndpoint_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=213)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_ConfigureEndpoint_Result.response">
<td><h3 id="UsbDci_ConfigureEndpoint_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_ConfigureEndpoint_Response'>UsbDci_ConfigureEndpoint_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_ConfigureEndpoint_Result.err">
<td><h3 id="UsbDci_ConfigureEndpoint_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_ConfigureEndpoint_Result.framework_err">
<td><h3 id="UsbDci_ConfigureEndpoint_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_ConnectToEndpoint_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_ConnectToEndpoint_Result data-text="UsbDci_ConnectToEndpoint_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=109)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_ConnectToEndpoint_Result.response">
<td><h3 id="UsbDci_ConnectToEndpoint_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_ConnectToEndpoint_Response'>UsbDci_ConnectToEndpoint_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_ConnectToEndpoint_Result.err">
<td><h3 id="UsbDci_ConnectToEndpoint_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_ConnectToEndpoint_Result.framework_err">
<td><h3 id="UsbDci_ConnectToEndpoint_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_DisableEndpoint_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_DisableEndpoint_Result data-text="UsbDci_DisableEndpoint_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=230)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_DisableEndpoint_Result.response">
<td><h3 id="UsbDci_DisableEndpoint_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_DisableEndpoint_Response'>UsbDci_DisableEndpoint_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_DisableEndpoint_Result.err">
<td><h3 id="UsbDci_DisableEndpoint_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_DisableEndpoint_Result.framework_err">
<td><h3 id="UsbDci_DisableEndpoint_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_DisconnectEndpoint_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_DisconnectEndpoint_Result data-text="UsbDci_DisconnectEndpoint_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=129)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_DisconnectEndpoint_Result.response">
<td><h3 id="UsbDci_DisconnectEndpoint_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_DisconnectEndpoint_Response'>UsbDci_DisconnectEndpoint_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_DisconnectEndpoint_Result.err">
<td><h3 id="UsbDci_DisconnectEndpoint_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_DisconnectEndpoint_Result.framework_err">
<td><h3 id="UsbDci_DisconnectEndpoint_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_EndpointClearStall_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_EndpointClearStall_Result data-text="UsbDci_EndpointClearStall_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=279)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_EndpointClearStall_Result.response">
<td><h3 id="UsbDci_EndpointClearStall_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_EndpointClearStall_Response'>UsbDci_EndpointClearStall_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_EndpointClearStall_Result.err">
<td><h3 id="UsbDci_EndpointClearStall_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_EndpointClearStall_Result.framework_err">
<td><h3 id="UsbDci_EndpointClearStall_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_EndpointSetStall_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_EndpointSetStall_Result data-text="UsbDci_EndpointSetStall_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=252)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_EndpointSetStall_Result.response">
<td><h3 id="UsbDci_EndpointSetStall_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_EndpointSetStall_Response'>UsbDci_EndpointSetStall_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_EndpointSetStall_Result.err">
<td><h3 id="UsbDci_EndpointSetStall_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_EndpointSetStall_Result.framework_err">
<td><h3 id="UsbDci_EndpointSetStall_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_FreeEndpoint_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_FreeEndpoint_Result data-text="UsbDci_FreeEndpoint_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=350)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_FreeEndpoint_Result.response">
<td><h3 id="UsbDci_FreeEndpoint_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_FreeEndpoint_Response'>UsbDci_FreeEndpoint_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_FreeEndpoint_Result.err">
<td><h3 id="UsbDci_FreeEndpoint_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_FreeEndpoint_Result.framework_err">
<td><h3 id="UsbDci_FreeEndpoint_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_GetHardwareInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_GetHardwareInfo_Result data-text="UsbDci_GetHardwareInfo_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=311)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_GetHardwareInfo_Result.response">
<td><h3 id="UsbDci_GetHardwareInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_GetHardwareInfo_Response'>UsbDci_GetHardwareInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_GetHardwareInfo_Result.err">
<td><h3 id="UsbDci_GetHardwareInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_GetHardwareInfo_Result.framework_err">
<td><h3 id="UsbDci_GetHardwareInfo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_SetInterface_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_SetInterface_Result data-text="UsbDci_SetInterface_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=152)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_SetInterface_Result.response">
<td><h3 id="UsbDci_SetInterface_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_SetInterface_Response'>UsbDci_SetInterface_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_SetInterface_Result.err">
<td><h3 id="UsbDci_SetInterface_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_SetInterface_Result.framework_err">
<td><h3 id="UsbDci_SetInterface_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_StartController_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_StartController_Result data-text="UsbDci_StartController_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=173)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_StartController_Result.response">
<td><h3 id="UsbDci_StartController_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_StartController_Response'>UsbDci_StartController_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_StartController_Result.err">
<td><h3 id="UsbDci_StartController_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_StartController_Result.framework_err">
<td><h3 id="UsbDci_StartController_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### UsbDci_StopController_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_StopController_Result data-text="UsbDci_StopController_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=189)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="UsbDci_StopController_Result.response">
<td><h3 id="UsbDci_StopController_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbDci_StopController_Response'>UsbDci_StopController_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_StopController_Result.err">
<td><h3 id="UsbDci_StopController_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="UsbDci_StopController_Result.framework_err">
<td><h3 id="UsbDci_StopController_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="MAX_CONTROL_REQUEST_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=354">MAX_CONTROL_REQUEST_LEN</a></td>
                <td>
                    <code>65508</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="MAX_ENDPOINTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=12">MAX_ENDPOINTS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_SUPPORTED_TYPES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=11">MAX_SUPPORTED_TYPES</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### UsbDciService {#UsbDciService data-text="UsbDciService"}

*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=420)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=421">device</a></td>
            <td>
                <code>fuchsia.hardware.usb.dci/UsbDci</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
