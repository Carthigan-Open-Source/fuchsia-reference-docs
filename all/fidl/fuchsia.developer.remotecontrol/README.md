<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.developer.remotecontrol



## **PROTOCOLS**

## ArchiveIterator {#ArchiveIterator}
*Defined in [fuchsia.developer.remotecontrol/diagnostics-bridge.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=57)*



### GetNext {#ArchiveIterator.GetNext}



#### Request {#ArchiveIterator.GetNext_Request}
&lt;EMPTY&gt;


#### Response {#ArchiveIterator.GetNext_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ArchiveIterator_GetNext_Result'>ArchiveIterator_GetNext_Result</a></code>
            </td>
        </tr></table>

## ForwardCallback {#ForwardCallback}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=88)*



### Forward {#ForwardCallback.Forward}



#### Request {#ForwardCallback.Forward_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr><tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr></table>



## RemoteControl {#RemoteControl}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=33)*



### AddId {#RemoteControl.AddId}



#### Request {#RemoteControl.AddId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#RemoteControl.AddId_Response}
&lt;EMPTY&gt;

### Connect {#RemoteControl.Connect}



#### Request {#RemoteControl.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>selector</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#Selector'>Selector</a></code>
            </td>
        </tr><tr>
            <td><code>service_chan</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#RemoteControl.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_Connect_Result'>RemoteControl_Connect_Result</a></code>
            </td>
        </tr></table>

### ForwardTcp {#RemoteControl.ForwardTcp}



#### Request {#RemoteControl.ForwardTcp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr><tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>


#### Response {#RemoteControl.ForwardTcp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_ForwardTcp_Result'>RemoteControl_ForwardTcp_Result</a></code>
            </td>
        </tr></table>

### IdentifyHost {#RemoteControl.IdentifyHost}



#### Request {#RemoteControl.IdentifyHost_Request}
&lt;EMPTY&gt;


#### Response {#RemoteControl.IdentifyHost_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_IdentifyHost_Result'>RemoteControl_IdentifyHost_Result</a></code>
            </td>
        </tr></table>

### OpenHub {#RemoteControl.OpenHub}



#### Request {#RemoteControl.OpenHub_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#RemoteControl.OpenHub_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_OpenHub_Result'>RemoteControl_OpenHub_Result</a></code>
            </td>
        </tr></table>

### ReverseTcp {#RemoteControl.ReverseTcp}



#### Request {#RemoteControl.ReverseTcp_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#SocketAddress'>SocketAddress</a></code>
            </td>
        </tr><tr>
            <td><code>client</code></td>
            <td>
                <code><a class='link' href='#ForwardCallback'>ForwardCallback</a></code>
            </td>
        </tr></table>


#### Response {#RemoteControl.ReverseTcp_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_ReverseTcp_Result'>RemoteControl_ReverseTcp_Result</a></code>
            </td>
        </tr></table>

### Select {#RemoteControl.Select}



#### Request {#RemoteControl.Select_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>selector</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#Selector'>Selector</a></code>
            </td>
        </tr></table>


#### Response {#RemoteControl.Select_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_Select_Result'>RemoteControl_Select_Result</a></code>
            </td>
        </tr></table>

## RemoteDiagnosticsBridge {#RemoteDiagnosticsBridge}
*Defined in [fuchsia.developer.remotecontrol/diagnostics-bridge.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=64)*



### Hello {#RemoteDiagnosticsBridge.Hello}

<p><b>DEPRECATED </b>- Hack method - will be removed shortly.</p>

#### Request {#RemoteDiagnosticsBridge.Hello_Request}
&lt;EMPTY&gt;


#### Response {#RemoteDiagnosticsBridge.Hello_Response}
&lt;EMPTY&gt;

### StreamDiagnostics {#RemoteDiagnosticsBridge.StreamDiagnostics}



#### Request {#RemoteDiagnosticsBridge.StreamDiagnostics_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#BridgeStreamParameters'>BridgeStreamParameters</a></code>
            </td>
        </tr><tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ArchiveIterator'>ArchiveIterator</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#RemoteDiagnosticsBridge.StreamDiagnostics_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RemoteDiagnosticsBridge_StreamDiagnostics_Result'>RemoteDiagnosticsBridge_StreamDiagnostics_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ArchiveIterator_GetNext_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ArchiveIterator_GetNext_Response data-text="ArchiveIterator_GetNext_Response"}
*Defined in [fuchsia.developer.remotecontrol/diagnostics-bridge.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=58)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ArchiveIterator_GetNext_Response.entry">
            <td><code>entry</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ArchiveIteratorEntry'>ArchiveIteratorEntry</a>&gt;[1]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### InlineData  {#InlineData data-text="InlineData"}
*Defined in [fuchsia.developer.remotecontrol/diagnostics-bridge.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=39)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InlineData.data">
            <td><code>data</code></td>
            <td>
                <code>string[32768]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="InlineData.truncated_chars">
            <td><code>truncated_chars</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p><b>DEPRECATED </b>- Data is no longer truncated, instead large messages use the socket variant of the DiagnosticsData union</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RemoteControl_Connect_Response  {#RemoteControl_Connect_Response data-text="RemoteControl_Connect_Response"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=53)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RemoteControl_Connect_Response.match">
            <td><code>match</code></td>
            <td>
                <code><a class='link' href='#ServiceMatch'>ServiceMatch</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RemoteControl_ForwardTcp_Response  {#RemoteControl_ForwardTcp_Response data-text="RemoteControl_ForwardTcp_Response"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=78)*




&lt;EMPTY&gt;

### RemoteControl_IdentifyHost_Response  {#RemoteControl_IdentifyHost_Response data-text="RemoteControl_IdentifyHost_Response"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=43)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RemoteControl_IdentifyHost_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#IdentifyHostResponse'>IdentifyHostResponse</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RemoteControl_OpenHub_Response  {#RemoteControl_OpenHub_Response data-text="RemoteControl_OpenHub_Response"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=41)*




&lt;EMPTY&gt;

### RemoteControl_ReverseTcp_Response  {#RemoteControl_ReverseTcp_Response data-text="RemoteControl_ReverseTcp_Response"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=85)*




&lt;EMPTY&gt;

### RemoteControl_Select_Response  {#RemoteControl_Select_Response data-text="RemoteControl_Select_Response"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=59)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RemoteControl_Select_Response.matches">
            <td><code>matches</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ServiceMatch'>ServiceMatch</a>&gt;[250]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RemoteDiagnosticsBridge_StreamDiagnostics_Response  {#RemoteDiagnosticsBridge_StreamDiagnostics_Response data-text="RemoteDiagnosticsBridge_StreamDiagnostics_Response"}
*Defined in [fuchsia.developer.remotecontrol/diagnostics-bridge.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=68)*




&lt;EMPTY&gt;

### ServiceMatch  {#ServiceMatch data-text="ServiceMatch"}
*Defined in [fuchsia.developer.remotecontrol/service-discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl;l=28)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ServiceMatch.moniker">
            <td><code>moniker</code></td>
            <td>
                <code>vector&lt;string&gt;[25]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ServiceMatch.subdir">
            <td><code>subdir</code></td>
            <td>
                <code>string[10]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ServiceMatch.service">
            <td><code>service</code></td>
            <td>
                <code>string[150]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ArchiveIteratorError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ArchiveIteratorError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/diagnostics-bridge.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=51)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ArchiveIteratorError.GENERIC_ERROR">
            <td><code>GENERIC_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ArchiveIteratorError.DATA_READ_FAILED">
            <td><code>DATA_READ_FAILED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ArchiveIteratorError.TRUNCATION_FAILED">
            <td><code>TRUNCATION_FAILED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### ConnectError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ConnectError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/service-discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ConnectError.NO_MATCHING_SERVICES">
            <td><code>NO_MATCHING_SERVICES</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ConnectError.MULTIPLE_MATCHING_SERVICES">
            <td><code>MULTIPLE_MATCHING_SERVICES</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ConnectError.SERVICE_DISCOVERY_FAILED">
            <td><code>SERVICE_DISCOVERY_FAILED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ConnectError.SERVICE_CONNECT_FAILED">
            <td><code>SERVICE_CONNECT_FAILED</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### IdentifyHostError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#IdentifyHostError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/host-identification.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl;l=25)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="IdentifyHostError.LIST_INTERFACES_FAILED">
            <td><code>LIST_INTERFACES_FAILED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="IdentifyHostError.GET_DEVICE_NAME_FAILED">
            <td><code>GET_DEVICE_NAME_FAILED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="IdentifyHostError.PROXY_CONNECTION_FAILED">
            <td><code>PROXY_CONNECTION_FAILED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### RebootType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RebootType}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RebootType.REBOOT">
            <td><code>REBOOT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="RebootType.RECOVERY">
            <td><code>RECOVERY</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="RebootType.BOOTLOADER">
            <td><code>BOOTLOADER</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### SelectError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SelectError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/service-discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl;l=23)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SelectError.SERVICE_DISCOVERY_FAILED">
            <td><code>SERVICE_DISCOVERY_FAILED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### StreamError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StreamError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/diagnostics-bridge.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=13)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StreamError.GENERIC_ERROR">
            <td><code>GENERIC_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="StreamError.MISSING_PARAMETER">
            <td><code>MISSING_PARAMETER</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="StreamError.UNSUPPORTED_PARAMETER">
            <td><code>UNSUPPORTED_PARAMETER</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="StreamError.SETUP_SUBSCRIPTION_FAILED">
            <td><code>SETUP_SUBSCRIPTION_FAILED</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### TunnelError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TunnelError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=23)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TunnelError.CONNECT_FAILED">
            <td><code>CONNECT_FAILED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="TunnelError.SOCKET_FAILED">
            <td><code>SOCKET_FAILED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="TunnelError.CALLBACK_ERROR">
            <td><code>CALLBACK_ERROR</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### ArchiveIteratorEntry [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ArchiveIteratorEntry data-text="ArchiveIteratorEntry"}


*Defined in [fuchsia.developer.remotecontrol/diagnostics-bridge.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=31)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ArchiveIteratorEntry.data">
            <td>1</td>
            <td><code>data</code></td>
            <td>
                <code>string[32768]</code>
            </td>
            <td><p><b>DEPRECATED </b>- The data is now sent using the diagnostics_data field</p>
</td>
        </tr><tr id="ArchiveIteratorEntry.truncated_chars">
            <td>2</td>
            <td><code>truncated_chars</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p><b>DEPRECATED </b>- The data is now sent using the diagnostics_data field</p>
</td>
        </tr><tr id="ArchiveIteratorEntry.diagnostics_data">
            <td>3</td>
            <td><code>diagnostics_data</code></td>
            <td>
                <code><a class='link' href='#DiagnosticsData'>DiagnosticsData</a></code>
            </td>
            <td>
</td>
        </tr></table>

### BridgeStreamParameters  {#BridgeStreamParameters data-text="BridgeStreamParameters"}


*Defined in [fuchsia.developer.remotecontrol/diagnostics-bridge.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=24)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="BridgeStreamParameters.stream_mode">
            <td>1</td>
            <td><code>stream_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#StreamMode'>StreamMode</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BridgeStreamParameters.data_type">
            <td>2</td>
            <td><code>data_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#DataType'>DataType</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BridgeStreamParameters.client_selector_configuration">
            <td>3</td>
            <td><code>client_selector_configuration</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#ClientSelectorConfiguration'>ClientSelectorConfiguration</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BridgeStreamParameters.accessor_path">
            <td>4</td>
            <td><code>accessor_path</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Path'>Path</a></code>
            </td>
            <td>
</td>
        </tr></table>

### IdentifyHostResponse  {#IdentifyHostResponse data-text="IdentifyHostResponse"}


*Defined in [fuchsia.developer.remotecontrol/host-identification.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl;l=11)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="IdentifyHostResponse.addresses">
            <td>1</td>
            <td><code>addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="IdentifyHostResponse.nodename">
            <td>2</td>
            <td><code>nodename</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr><tr id="IdentifyHostResponse.boot_timestamp_nanos">
            <td>3</td>
            <td><code>boot_timestamp_nanos</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr><tr id="IdentifyHostResponse.serial_number">
            <td>4</td>
            <td><code>serial_number</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr><tr id="IdentifyHostResponse.ids">
            <td>5</td>
            <td><code>ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="IdentifyHostResponse.product_config">
            <td>6</td>
            <td><code>product_config</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
        </tr><tr id="IdentifyHostResponse.board_config">
            <td>7</td>
            <td><code>board_config</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### ArchiveIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ArchiveIterator_GetNext_Result data-text="ArchiveIterator_GetNext_Result"}
*Defined in [fuchsia.developer.remotecontrol/diagnostics-bridge.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=58)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ArchiveIterator_GetNext_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ArchiveIterator_GetNext_Response'>ArchiveIterator_GetNext_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ArchiveIterator_GetNext_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ArchiveIteratorError'>ArchiveIteratorError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DiagnosticsData [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DiagnosticsData data-text="DiagnosticsData"}
*Defined in [fuchsia.developer.remotecontrol/diagnostics-bridge.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=46)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DiagnosticsData.inline">
            <td>1</td>
            <td><code>inline</code></td>
            <td>
                <code><a class='link' href='#InlineData'>InlineData</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DiagnosticsData.socket">
            <td>2</td>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td>
</td>
        </tr></table>

### RemoteControl_Connect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RemoteControl_Connect_Result data-text="RemoteControl_Connect_Result"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=53)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RemoteControl_Connect_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_Connect_Response'>RemoteControl_Connect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RemoteControl_Connect_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ConnectError'>ConnectError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RemoteControl_ForwardTcp_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RemoteControl_ForwardTcp_Result data-text="RemoteControl_ForwardTcp_Result"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=78)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RemoteControl_ForwardTcp_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_ForwardTcp_Response'>RemoteControl_ForwardTcp_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RemoteControl_ForwardTcp_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TunnelError'>TunnelError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RemoteControl_IdentifyHost_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RemoteControl_IdentifyHost_Result data-text="RemoteControl_IdentifyHost_Result"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=43)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RemoteControl_IdentifyHost_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_IdentifyHost_Response'>RemoteControl_IdentifyHost_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RemoteControl_IdentifyHost_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#IdentifyHostError'>IdentifyHostError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RemoteControl_OpenHub_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RemoteControl_OpenHub_Result data-text="RemoteControl_OpenHub_Result"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=41)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RemoteControl_OpenHub_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_OpenHub_Response'>RemoteControl_OpenHub_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RemoteControl_OpenHub_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RemoteControl_ReverseTcp_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RemoteControl_ReverseTcp_Result data-text="RemoteControl_ReverseTcp_Result"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=85)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RemoteControl_ReverseTcp_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_ReverseTcp_Response'>RemoteControl_ReverseTcp_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RemoteControl_ReverseTcp_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TunnelError'>TunnelError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RemoteControl_Select_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RemoteControl_Select_Result data-text="RemoteControl_Select_Result"}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=59)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RemoteControl_Select_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_Select_Response'>RemoteControl_Select_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RemoteControl_Select_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SelectError'>SelectError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RemoteDiagnosticsBridge_StreamDiagnostics_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RemoteDiagnosticsBridge_StreamDiagnostics_Result data-text="RemoteDiagnosticsBridge_StreamDiagnostics_Result"}
*Defined in [fuchsia.developer.remotecontrol/diagnostics-bridge.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=68)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RemoteDiagnosticsBridge_StreamDiagnostics_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteDiagnosticsBridge_StreamDiagnostics_Response'>RemoteDiagnosticsBridge_StreamDiagnostics_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RemoteDiagnosticsBridge_StreamDiagnostics_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#StreamError'>StreamError</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_COMPONENT_SUBDIR_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl;l=8">MAX_COMPONENT_SUBDIR_LEN</a></td>
            <td>
                    <code>10</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_CONNECT_MATCHES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=12">MAX_CONNECT_MATCHES</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_ENTRIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/diagnostics-bridge.fidl;l=11">MAX_ENTRIES</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>int32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_MONIKER_SEGMENT_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl;l=10">MAX_MONIKER_SEGMENT_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NUM_MATCHES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl;l=11">MAX_NUM_MATCHES</a></td>
            <td>
                    <code>250</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_SERVICE_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl;l=9">MAX_SERVICE_NAME_LEN</a></td>
            <td>
                    <code>150</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    
</table>



