<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.dci

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## UsbDci {#UsbDci}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=83)*


### AllocEndpoint {#UsbDci.AllocEndpoint}

<p>Requests the DCI driver to allocate a physical endpoint.</p>
<p>This is used by the peripheral manager to dynamically allocate a physical
endpoint matching the requested <code>direction</code>, <code>endpoint_type</code>, and
<code>max_packet_size</code> specified in <a class='link' href='#EndpointAllocationRequest'>EndpointAllocationRequest</a>. This method
must only be called if <code>GetHardwareInfo</code> reported <code>supports_dynamic_ep_sizing</code>
as true.</p>
<p>The allocation is atomic. If the DCI driver cannot satisfy the request,
it returns an error and no hardware state is modified.</p>
<p>Closing the <code>UsbDci</code> channel will automatically free all endpoints
allocated through it.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_IO_NOT_PRESENT</code>: The DCI controller is not ready to take
allocation requests (for example, in controller drivers that update hardware
registers during allocation, if underlying hardware conditions such as power,
clocks, reset, or MMIO accessibility have not yet been met).</li>
<li><code>ZX_ERR_NO_RESOURCES</code>: No physical endpoints matching the request
are available.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The DCI driver does not support dynamic
endpoint allocation.</li>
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

<p>Configure and endpoint with the given configuration.</p>
<p>See usb20 9.6.6</p>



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

<p>Connects to endpoint. Returns</p>
<ul>
<li>ZX_ERR_NOT_FOUND: if endpoint address does not exist.</li>
<li>ZX_ERR_ALREADY_BOUND: if the endpoint is already bound.</li>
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

### EndpointClearStall {#UsbDci.EndpointClearStall}

<p>Clear stall condition for the given endpoint.</p>
<p>See usb32 8.5.3.4</p>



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

<p>Set stall condition for the given endpoint.</p>
<p>See usb20 8.5.3.4</p>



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

<p>Frees a previously dynamically allocated endpoint.</p>
<p>Releases the physical endpoint back to the DCI driver's pool. The endpoint
must be disabled via <code>DisableEndpoint</code> before calling this method.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_IO_NOT_PRESENT</code>: The DCI controller is not ready or accessible
to process endpoint deallocation requests.</li>
<li><code>ZX_ERR_NOT_FOUND</code>: The endpoint was not dynamically allocated.</li>
<li><code>ZX_ERR_BAD_STATE</code>: The endpoint is still active or enabled.</li>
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

<p>Queries the DCI driver for hardware-specific endpoint limits.</p>
<p>This method retrieves the static endpoint configuration and capabilities
of the DCI controller. It is typically called once by the peripheral
manager during startup.</p>
<ul>
<li>error:
<ul>
<li><code>ZX_ERR_IO_NOT_PRESENT</code>: The DCI controller is not ready or accessible
to handle hardware queries (for example, if underlying hardware conditions
such as power, clock enablement, or MMIO register accessibility have not yet
been met).</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The DCI driver does not support hardware
queries (legacy driver).</li>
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

<p>Bind the interface as given by the child node.</p>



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

<p>Start running in peripheral mode. Connects the device to the host. Usually called when all
functions are ready.</p>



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

<p>Stop running in peripheral mode. Disconnects the device from the host. Usually called when
a function is cleared.</p>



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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=202)*
<p>Interface for parent (typically DCI driver) to call into its child
(currently usb-peripheral driver). UsbDci::Use SetInterface() to bind
client_end in the parent driver.</p>


### Control {#UsbDciInterface.Control}

<p>Dispatch a control transaction.</p>
<p>See usb20 8.5.3 and 9.6</p>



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

<p>Inform driver of current port connection state.</p>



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

<p>Inform driver of current bus speed.</p>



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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=209)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UsbDciInterface_Control_Response.read">
            <td><code>read</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UsbDciInterface_SetConnected_Response  {#UsbDciInterface_SetConnected_Response data-text="UsbDciInterface_SetConnected_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=216)*

&lt;EMPTY&gt;

### UsbDciInterface_SetSpeed_Response  {#UsbDciInterface_SetSpeed_Response data-text="UsbDciInterface_SetSpeed_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=221)*

&lt;EMPTY&gt;

### UsbDci_AllocEndpoint_Response  {#UsbDci_AllocEndpoint_Response data-text="UsbDci_AllocEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=177)*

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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=135)*

&lt;EMPTY&gt;

### UsbDci_ConfigureEndpoint_Response  {#UsbDci_ConfigureEndpoint_Response data-text="UsbDci_ConfigureEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=111)*

&lt;EMPTY&gt;

### UsbDci_ConnectToEndpoint_Response  {#UsbDci_ConnectToEndpoint_Response data-text="UsbDci_ConnectToEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=90)*

&lt;EMPTY&gt;

### UsbDci_DisableEndpoint_Response  {#UsbDci_DisableEndpoint_Response data-text="UsbDci_DisableEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=116)*

&lt;EMPTY&gt;

### UsbDci_EndpointClearStall_Response  {#UsbDci_EndpointClearStall_Response data-text="UsbDci_EndpointClearStall_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=130)*

&lt;EMPTY&gt;

### UsbDci_EndpointSetStall_Response  {#UsbDci_EndpointSetStall_Response data-text="UsbDci_EndpointSetStall_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=123)*

&lt;EMPTY&gt;

### UsbDci_FreeEndpoint_Response  {#UsbDci_FreeEndpoint_Response data-text="UsbDci_FreeEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=193)*

&lt;EMPTY&gt;

### UsbDci_GetHardwareInfo_Response  {#UsbDci_GetHardwareInfo_Response data-text="UsbDci_GetHardwareInfo_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=150)*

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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=95)*

&lt;EMPTY&gt;

### UsbDci_StartController_Response  {#UsbDci_StartController_Response data-text="UsbDci_StartController_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=99)*

&lt;EMPTY&gt;

### UsbDci_StopController_Response  {#UsbDci_StopController_Response data-text="UsbDci_StopController_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=103)*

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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=209)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=216)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=221)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=177)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=135)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=111)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=90)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=116)*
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

### UsbDci_EndpointClearStall_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_EndpointClearStall_Result data-text="UsbDci_EndpointClearStall_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=130)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=123)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=193)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=150)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=95)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=99)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=103)*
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=197">MAX_CONTROL_REQUEST_LEN</a></td>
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

*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=224)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=225">device</a></td>
            <td>
                <code>fuchsia.hardware.usb.dci/UsbDci</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
