<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.usb.dci

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## UsbDci {#UsbDci}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=14)*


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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=75)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=82)*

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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=89)*

&lt;EMPTY&gt;

### UsbDciInterface_SetSpeed_Response  {#UsbDciInterface_SetSpeed_Response data-text="UsbDciInterface_SetSpeed_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=94)*

&lt;EMPTY&gt;

### UsbDci_CancelAll_Response  {#UsbDci_CancelAll_Response data-text="UsbDci_CancelAll_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=66)*

&lt;EMPTY&gt;

### UsbDci_ConfigureEndpoint_Response  {#UsbDci_ConfigureEndpoint_Response data-text="UsbDci_ConfigureEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=42)*

&lt;EMPTY&gt;

### UsbDci_ConnectToEndpoint_Response  {#UsbDci_ConnectToEndpoint_Response data-text="UsbDci_ConnectToEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=21)*

&lt;EMPTY&gt;

### UsbDci_DisableEndpoint_Response  {#UsbDci_DisableEndpoint_Response data-text="UsbDci_DisableEndpoint_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=47)*

&lt;EMPTY&gt;

### UsbDci_EndpointClearStall_Response  {#UsbDci_EndpointClearStall_Response data-text="UsbDci_EndpointClearStall_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=61)*

&lt;EMPTY&gt;

### UsbDci_EndpointSetStall_Response  {#UsbDci_EndpointSetStall_Response data-text="UsbDci_EndpointSetStall_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=54)*

&lt;EMPTY&gt;

### UsbDci_SetInterface_Response  {#UsbDci_SetInterface_Response data-text="UsbDci_SetInterface_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=26)*

&lt;EMPTY&gt;

### UsbDci_StartController_Response  {#UsbDci_StartController_Response data-text="UsbDci_StartController_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=30)*

&lt;EMPTY&gt;

### UsbDci_StopController_Response  {#UsbDci_StopController_Response data-text="UsbDci_StopController_Response"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=34)*

&lt;EMPTY&gt;




## **UNIONS**

### UsbDciInterface_Control_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDciInterface_Control_Result data-text="UsbDciInterface_Control_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=82)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=89)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=94)*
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

### UsbDci_CancelAll_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_CancelAll_Result data-text="UsbDci_CancelAll_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=66)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=42)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=21)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=47)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=61)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=54)*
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

### UsbDci_SetInterface_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#UsbDci_SetInterface_Result data-text="UsbDci_SetInterface_Result"}
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=26)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=30)*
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
*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=34)*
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=70">MAX_CONTROL_REQUEST_LEN</a></td>
                <td>
                    <code>65508</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### UsbDciService {#UsbDciService data-text="UsbDciService"}

*Defined in [fuchsia.hardware.usb.dci/usb-dci.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=97)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.dci/usb-dci.fidl;l=98">device</a></td>
            <td>
                <code>fuchsia.hardware.usb.dci/UsbDci</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
