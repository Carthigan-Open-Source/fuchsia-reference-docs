<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.developer.remotecontrol

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>


## **PROTOCOLS**

## RemoteControl {#RemoteControl}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=32)*


### ConnectCapability {#RemoteControl.ConnectCapability}

<p>Connects a channel to a service, given a moniker and a channel iff the component identified
by the given moniker exposes a capability of the requested name.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 25</span></div>



#### Request {#RemoteControl.ConnectCapability_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>capability_set</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys2/'>fuchsia.sys2</a>/<a class='link' href='../fuchsia.sys2/#OpenDirType'>OpenDirType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>capability_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>server_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#RemoteControl.ConnectCapability_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_ConnectCapability_Result'>RemoteControl_ConnectCapability_Result</a></code>
            </td>
        </tr>
</table>

### DeprecatedOpenCapability {#RemoteControl.DeprecatedOpenCapability}

<p>[DEPRECATED - Use ConnectCapability instead.]</p>
<p>Connects a channel to a service, given a moniker and a channel iff the component identified
by the given moniker exposes a capability of the requested name.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span>  <span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#RemoteControl.DeprecatedOpenCapability_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>capability_set</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys2/'>fuchsia.sys2</a>/<a class='link' href='../fuchsia.sys2/#OpenDirType'>OpenDirType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>capability_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>server_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OpenFlags'>OpenFlags</a></code>
            </td>
        </tr>
</table>


#### Response {#RemoteControl.DeprecatedOpenCapability_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_DeprecatedOpenCapability_Result'>RemoteControl_DeprecatedOpenCapability_Result</a></code>
            </td>
        </tr>
</table>

### EchoString {#RemoteControl.EchoString}

<p>Returns the input.</p>



#### Request {#RemoteControl.EchoString_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>string:255</code>
            </td>
        </tr>
</table>


#### Response {#RemoteControl.EchoString_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>response</code></td>
            <td>
                <code>string:255</code>
            </td>
        </tr>
</table>

### GetBootTime {#RemoteControl.GetBootTime}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#RemoteControl.GetBootTime_Request}

&lt;EMPTY&gt;


#### Response {#RemoteControl.GetBootTime_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#InstantBoot'>InstantBoot</a></code>
            </td>
        </tr>
</table>

### GetTime {#RemoteControl.GetTime}




#### Request {#RemoteControl.GetTime_Request}

&lt;EMPTY&gt;


#### Response {#RemoteControl.GetTime_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#InstantMono'>InstantMono</a></code>
            </td>
        </tr>
</table>

### IdentifyHost {#RemoteControl.IdentifyHost}




#### Request {#RemoteControl.IdentifyHost_Request}

&lt;EMPTY&gt;


#### Response {#RemoteControl.IdentifyHost_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_IdentifyHost_Result'>RemoteControl_IdentifyHost_Result</a></code>
            </td>
        </tr>
</table>

### LogMessage {#RemoteControl.LogMessage}

<p>Writes a string to the syslog on the device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>



#### Request {#RemoteControl.LogMessage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>tag</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>message</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>severity</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics.types/'>fuchsia.diagnostics.types</a>/<a class='link' href='../fuchsia.diagnostics.types/#Severity'>Severity</a></code>
            </td>
        </tr>
</table>


#### Response {#RemoteControl.LogMessage_Response}

&lt;EMPTY&gt;


## **STRUCTS**

### CompatibilityInfo  {#CompatibilityInfo data-text="CompatibilityInfo"}
*Defined in [fuchsia.developer.remotecontrol/host-identification.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl;l=27)*
<p>Compatibility information about the target</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CompatibilityInfo.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#CompatibilityState'>CompatibilityState</a></code>
            </td>
            <td><p>The state of the compatibity between the host tools and the target.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CompatibilityInfo.platform_abi">
            <td><code>platform_abi</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The ABI revision of the target platform.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CompatibilityInfo.message">
            <td><code>message</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A status message string suitable for displaying to english reading users.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RemoteControl_ConnectCapability_Response  {#RemoteControl_ConnectCapability_Response data-text="RemoteControl_ConnectCapability_Response"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=67)*

&lt;EMPTY&gt;

### RemoteControl_DeprecatedOpenCapability_Response  {#RemoteControl_DeprecatedOpenCapability_Response data-text="RemoteControl_DeprecatedOpenCapability_Response"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=109)*

&lt;EMPTY&gt;

### RemoteControl_IdentifyHost_Response  {#RemoteControl_IdentifyHost_Response data-text="RemoteControl_IdentifyHost_Response"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=55)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RemoteControl_IdentifyHost_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#IdentifyHostResponse'>IdentifyHostResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### CompatibilityState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CompatibilityState data-text="CompatibilityState"}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/host-identification.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl;l=13)*
<p>State of the compatibility between the host tools and the target.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CompatibilityState.ERROR">
<td><h3 id="CompatibilityState.ERROR" class="add-link hide-from-toc">ERROR</h3></td>
            <td><code>0</code></td>
            <td><p>An error was encountered determining the compatibility status.</p>
</td>
        </tr>
        <tr id="CompatibilityState.ABSENT">
<td><h3 id="CompatibilityState.ABSENT" class="add-link hide-from-toc">ABSENT</h3></td>
            <td><code>1</code></td>
            <td><p>The compatibility information is not present.</p>
</td>
        </tr>
        <tr id="CompatibilityState.SUPPORTED">
<td><h3 id="CompatibilityState.SUPPORTED" class="add-link hide-from-toc">SUPPORTED</h3></td>
            <td><code>2</code></td>
            <td><p>ABI revision is supported</p>
</td>
        </tr>
        <tr id="CompatibilityState.UNKNOWN">
<td><h3 id="CompatibilityState.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>3</code></td>
            <td><p>ABI revision was not recognized.</p>
</td>
        </tr>
        <tr id="CompatibilityState.UNSUPPORTED">
<td><h3 id="CompatibilityState.UNSUPPORTED" class="add-link hide-from-toc">UNSUPPORTED</h3></td>
            <td><code>4</code></td>
            <td><p>ABI revision it presented is not supported.</p>
</td>
        </tr>
</table>

### ConnectCapabilityError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConnectCapabilityError data-text="ConnectCapabilityError"}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/service-discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl;l=6)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConnectCapabilityError.INVALID_MONIKER">
<td><h3 id="ConnectCapabilityError.INVALID_MONIKER" class="add-link hide-from-toc">INVALID_MONIKER</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ConnectCapabilityError.NO_MATCHING_CAPABILITIES">
<td><h3 id="ConnectCapabilityError.NO_MATCHING_CAPABILITIES" class="add-link hide-from-toc">NO_MATCHING_CAPABILITIES</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ConnectCapabilityError.NO_MATCHING_COMPONENT">
<td><h3 id="ConnectCapabilityError.NO_MATCHING_COMPONENT" class="add-link hide-from-toc">NO_MATCHING_COMPONENT</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ConnectCapabilityError.CAPABILITY_CONNECT_FAILED">
<td><h3 id="ConnectCapabilityError.CAPABILITY_CONNECT_FAILED" class="add-link hide-from-toc">CAPABILITY_CONNECT_FAILED</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### IdentifyHostError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#IdentifyHostError data-text="IdentifyHostError"}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/host-identification.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl;l=66)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="IdentifyHostError.LIST_INTERFACES_FAILED">
<td><h3 id="IdentifyHostError.LIST_INTERFACES_FAILED" class="add-link hide-from-toc">LIST_INTERFACES_FAILED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="IdentifyHostError.GET_DEVICE_NAME_FAILED">
<td><h3 id="IdentifyHostError.GET_DEVICE_NAME_FAILED" class="add-link hide-from-toc">GET_DEVICE_NAME_FAILED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="IdentifyHostError.PROXY_CONNECTION_FAILED">
<td><h3 id="IdentifyHostError.PROXY_CONNECTION_FAILED" class="add-link hide-from-toc">PROXY_CONNECTION_FAILED</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### TunnelError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TunnelError data-text="TunnelError"}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=20)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TunnelError.CONNECT_FAILED">
<td><h3 id="TunnelError.CONNECT_FAILED" class="add-link hide-from-toc">CONNECT_FAILED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="TunnelError.SOCKET_FAILED">
<td><h3 id="TunnelError.SOCKET_FAILED" class="add-link hide-from-toc">SOCKET_FAILED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="TunnelError.CALLBACK_ERROR">
<td><h3 id="TunnelError.CALLBACK_ERROR" class="add-link hide-from-toc">CALLBACK_ERROR</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### IdentifyHostResponse  {#IdentifyHostResponse data-text="IdentifyHostResponse"}


*Defined in [fuchsia.developer.remotecontrol/host-identification.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl;l=38)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="IdentifyHostResponse.nodename">
<td><h3 id="IdentifyHostResponse.nodename" class="add-link hide-from-toc">2</h3></td>
            <td><code>nodename</code></td>
            <td>
                <code>string:255</code>
            </td>
            <td></td>
        </tr>
        <tr id="IdentifyHostResponse.boot_timestamp_nanos">
<td><h3 id="IdentifyHostResponse.boot_timestamp_nanos" class="add-link hide-from-toc">3</h3></td>
            <td><code>boot_timestamp_nanos</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="IdentifyHostResponse.serial_number">
<td><h3 id="IdentifyHostResponse.serial_number" class="add-link hide-from-toc">4</h3></td>
            <td><code>serial_number</code></td>
            <td>
                <code>string:255</code>
            </td>
            <td></td>
        </tr>
        <tr id="IdentifyHostResponse.ids">
<td><h3 id="IdentifyHostResponse.ids" class="add-link hide-from-toc">5</h3></td>
            <td><code>ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="IdentifyHostResponse.product_config">
<td><h3 id="IdentifyHostResponse.product_config" class="add-link hide-from-toc">6</h3></td>
            <td><code>product_config</code></td>
            <td>
                <code>string:100</code>
            </td>
            <td></td>
        </tr>
        <tr id="IdentifyHostResponse.board_config">
<td><h3 id="IdentifyHostResponse.board_config" class="add-link hide-from-toc">7</h3></td>
            <td><code>board_config</code></td>
            <td>
                <code>string:100</code>
            </td>
            <td></td>
        </tr>
        <tr id="IdentifyHostResponse.addresses">
<td><h3 id="IdentifyHostResponse.addresses" class="add-link hide-from-toc">8</h3></td>
            <td><code>addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a>&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="IdentifyHostResponse.boot_id">
<td><h3 id="IdentifyHostResponse.boot_id" class="add-link hide-from-toc">9</h3></td>
            <td><code>boot_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
</table>


## **UNIONS**

### RemoteControl_ConnectCapability_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RemoteControl_ConnectCapability_Result data-text="RemoteControl_ConnectCapability_Result"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=67)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RemoteControl_ConnectCapability_Result.response">
<td><h3 id="RemoteControl_ConnectCapability_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_ConnectCapability_Response'>RemoteControl_ConnectCapability_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RemoteControl_ConnectCapability_Result.err">
<td><h3 id="RemoteControl_ConnectCapability_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ConnectCapabilityError'>ConnectCapabilityError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RemoteControl_ConnectCapability_Result.framework_err">
<td><h3 id="RemoteControl_ConnectCapability_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RemoteControl_DeprecatedOpenCapability_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RemoteControl_DeprecatedOpenCapability_Result data-text="RemoteControl_DeprecatedOpenCapability_Result"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=109)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RemoteControl_DeprecatedOpenCapability_Result.response">
<td><h3 id="RemoteControl_DeprecatedOpenCapability_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_DeprecatedOpenCapability_Response'>RemoteControl_DeprecatedOpenCapability_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RemoteControl_DeprecatedOpenCapability_Result.err">
<td><h3 id="RemoteControl_DeprecatedOpenCapability_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ConnectCapabilityError'>ConnectCapabilityError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RemoteControl_DeprecatedOpenCapability_Result.framework_err">
<td><h3 id="RemoteControl_DeprecatedOpenCapability_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RemoteControl_IdentifyHost_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RemoteControl_IdentifyHost_Result data-text="RemoteControl_IdentifyHost_Result"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=55)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RemoteControl_IdentifyHost_Result.response">
<td><h3 id="RemoteControl_IdentifyHost_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_IdentifyHost_Response'>RemoteControl_IdentifyHost_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RemoteControl_IdentifyHost_Result.err">
<td><h3 id="RemoteControl_IdentifyHost_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#IdentifyHostError'>IdentifyHostError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RemoteControl_IdentifyHost_Result.framework_err">
<td><h3 id="RemoteControl_IdentifyHost_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="MAX_CONNECT_MATCHES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=18">MAX_CONNECT_MATCHES</a></td>
                <td>
                    <code>5</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_NUM_MATCHES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=17">MAX_NUM_MATCHES</a></td>
                <td>
                    <code>250</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="NODE_NAME_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl;l=10">NODE_NAME_MAX</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>
