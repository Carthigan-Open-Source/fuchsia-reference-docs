<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.starnix.container

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>


## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=32)*


### GetJobHandle {#Controller.GetJobHandle}

<p>Returns the job handle of the container.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Controller.GetJobHandle_Request}

&lt;EMPTY&gt;


#### Response {#Controller.GetJobHandle_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_GetJobHandle_Result'>Controller_GetJobHandle_Result</a></code>
            </td>
        </tr>
</table>

### GetVmoReferences {#Controller.GetVmoReferences}

<p>Returns all processes that have open files that are backed by a vmo with koid.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Controller.GetVmoReferences_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ControllerGetVmoReferencesRequest'>ControllerGetVmoReferencesRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Controller.GetVmoReferences_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_GetVmoReferences_Result'>Controller_GetVmoReferences_Result</a></code>
            </td>
        </tr>
</table>

### SpawnConsole {#Controller.SpawnConsole}

<p>Spawn a console for debugging in the container. For testing, prefer launching Linux programs
as components with the <code>starnix_container</code> runner.</p>
<p>Returns when the console exits.</p>



#### Request {#Controller.SpawnConsole_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ControllerSpawnConsoleRequest'>ControllerSpawnConsoleRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Controller.SpawnConsole_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_SpawnConsole_Result'>Controller_SpawnConsole_Result</a></code>
            </td>
        </tr>
</table>

### VsockConnect {#Controller.VsockConnect}

<p>Connects <code>bridge_socket</code> to a vsocket at <code>port</code> in the container.</p>



#### Request {#Controller.VsockConnect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ControllerVsockConnectRequest'>ControllerVsockConnectRequest</a></code>
            </td>
        </tr>
</table>


## SocketTunnel {#SocketTunnel}
*Defined in [fuchsia.starnix.container/socket_tunnel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/socket_tunnel.fidl;l=12)*
<p>Open a socket on the remote end with a provided label,
and return a zx::handle to the socket for local client.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### OpenSocket {#SocketTunnel.OpenSocket}




#### Request {#SocketTunnel.OpenSocket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SocketTunnelOpenSocketRequest'>SocketTunnelOpenSocketRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#SocketTunnel.OpenSocket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SocketTunnel_OpenSocket_Result'>SocketTunnel_OpenSocket_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### ConsoleWindowSize  {#ConsoleWindowSize data-text="ConsoleWindowSize"}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=9)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ConsoleWindowSize.rows">
            <td><code>rows</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ConsoleWindowSize.cols">
            <td><code>cols</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ConsoleWindowSize.x_pixels">
            <td><code>x_pixels</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ConsoleWindowSize.y_pixels">
            <td><code>y_pixels</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Controller_SpawnConsole_Response  {#Controller_SpawnConsole_Response data-text="Controller_SpawnConsole_Response"}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=50)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Controller_SpawnConsole_Response.exit_code">
            <td><code>exit_code</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### SpawnConsoleError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SpawnConsoleError data-text="SpawnConsoleError"}
Type: <code>uint32</code>

*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=69)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SpawnConsoleError.INVALID_ARGS">
<td><h3 id="SpawnConsoleError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>1</code></td>
            <td><p>A required table field was missing or otherwise invalid.</p>
</td>
        </tr>
        <tr id="SpawnConsoleError.CANCELED">
<td><h3 id="SpawnConsoleError.CANCELED" class="add-link hide-from-toc">CANCELED</h3></td>
            <td><code>2</code></td>
            <td><p>The console process exited without a normal return code.</p>
</td>
        </tr>
</table>


## **TABLES**

### ControllerGetVmoReferencesRequest  {#ControllerGetVmoReferencesRequest data-text="ControllerGetVmoReferencesRequest"}


*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=56)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControllerGetVmoReferencesRequest.koid">
<td><h3 id="ControllerGetVmoReferencesRequest.koid" class="add-link hide-from-toc">1</h3></td>
            <td><code>koid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### ControllerSpawnConsoleRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ControllerSpawnConsoleRequest data-text="ControllerSpawnConsoleRequest"}


*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=43)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControllerSpawnConsoleRequest.console_in">
<td><h3 id="ControllerSpawnConsoleRequest.console_in" class="add-link hide-from-toc">1</h3></td>
            <td><code>console_in</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="ControllerSpawnConsoleRequest.console_out">
<td><h3 id="ControllerSpawnConsoleRequest.console_out" class="add-link hide-from-toc">2</h3></td>
            <td><code>console_out</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="ControllerSpawnConsoleRequest.binary_path">
<td><h3 id="ControllerSpawnConsoleRequest.binary_path" class="add-link hide-from-toc">3</h3></td>
            <td><code>binary_path</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr>
        <tr id="ControllerSpawnConsoleRequest.argv">
<td><h3 id="ControllerSpawnConsoleRequest.argv" class="add-link hide-from-toc">4</h3></td>
            <td><code>argv</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="ControllerSpawnConsoleRequest.environ">
<td><h3 id="ControllerSpawnConsoleRequest.environ" class="add-link hide-from-toc">5</h3></td>
            <td><code>environ</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="ControllerSpawnConsoleRequest.window_size">
<td><h3 id="ControllerSpawnConsoleRequest.window_size" class="add-link hide-from-toc">6</h3></td>
            <td><code>window_size</code></td>
            <td>
                <code><a class='link' href='#ConsoleWindowSize'>ConsoleWindowSize</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ControllerVsockConnectRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ControllerVsockConnectRequest data-text="ControllerVsockConnectRequest"}


*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=34)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControllerVsockConnectRequest.port">
<td><h3 id="ControllerVsockConnectRequest.port" class="add-link hide-from-toc">1</h3></td>
            <td><code>port</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="ControllerVsockConnectRequest.bridge_socket">
<td><h3 id="ControllerVsockConnectRequest.bridge_socket" class="add-link hide-from-toc">2</h3></td>
            <td><code>bridge_socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_GetJobHandle_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_GetJobHandle_Response data-text="Controller_GetJobHandle_Response"}


*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=64)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_GetJobHandle_Response.job">
<td><h3 id="Controller_GetJobHandle_Response.job" class="add-link hide-from-toc">1</h3></td>
            <td><code>job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_GetVmoReferences_Response  {#Controller_GetVmoReferences_Response data-text="Controller_GetVmoReferences_Response"}


*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=58)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_GetVmoReferences_Response.references">
<td><h3 id="Controller_GetVmoReferences_Response.references" class="add-link hide-from-toc">1</h3></td>
            <td><code>references</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#VmoReference'>VmoReference</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### SocketTunnelOpenSocketRequest  {#SocketTunnelOpenSocketRequest data-text="SocketTunnelOpenSocketRequest"}


*Defined in [fuchsia.starnix.container/socket_tunnel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/socket_tunnel.fidl;l=13)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SocketTunnelOpenSocketRequest.socket_label">
<td><h3 id="SocketTunnelOpenSocketRequest.socket_label" class="add-link hide-from-toc">1</h3></td>
            <td><code>socket_label</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr>
</table>

### SocketTunnel_OpenSocket_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SocketTunnel_OpenSocket_Response data-text="SocketTunnel_OpenSocket_Response"}


*Defined in [fuchsia.starnix.container/socket_tunnel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/socket_tunnel.fidl;l=15)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SocketTunnel_OpenSocket_Response.client_socket">
<td><h3 id="SocketTunnel_OpenSocket_Response.client_socket" class="add-link hide-from-toc">1</h3></td>
            <td><code>client_socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### VmoReference  {#VmoReference data-text="VmoReference"}


*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=17)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VmoReference.process_name">
<td><h3 id="VmoReference.process_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>process_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the process containing a file backed by the vmo.</p>
</td>
        </tr>
        <tr id="VmoReference.pid">
<td><h3 id="VmoReference.pid" class="add-link hide-from-toc">2</h3></td>
            <td><code>pid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The Starnix pid of the process containing a file backed by the vmo.</p>
</td>
        </tr>
        <tr id="VmoReference.fd">
<td><h3 id="VmoReference.fd" class="add-link hide-from-toc">3</h3></td>
            <td><code>fd</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>The file descriptor number in the process that refers to the vmo.</p>
</td>
        </tr>
        <tr id="VmoReference.koid">
<td><h3 id="VmoReference.koid" class="add-link hide-from-toc">4</h3></td>
            <td><code>koid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The koid of the vmo.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Controller_GetJobHandle_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_GetJobHandle_Result data-text="Controller_GetJobHandle_Result"}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=64)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_GetJobHandle_Result.response">
<td><h3 id="Controller_GetJobHandle_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_GetJobHandle_Response'>Controller_GetJobHandle_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_GetJobHandle_Result.framework_err">
<td><h3 id="Controller_GetJobHandle_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_GetVmoReferences_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_GetVmoReferences_Result data-text="Controller_GetVmoReferences_Result"}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=58)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_GetVmoReferences_Result.response">
<td><h3 id="Controller_GetVmoReferences_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_GetVmoReferences_Response'>Controller_GetVmoReferences_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_GetVmoReferences_Result.framework_err">
<td><h3 id="Controller_GetVmoReferences_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_SpawnConsole_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_SpawnConsole_Result data-text="Controller_SpawnConsole_Result"}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=50)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_SpawnConsole_Result.response">
<td><h3 id="Controller_SpawnConsole_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_SpawnConsole_Response'>Controller_SpawnConsole_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_SpawnConsole_Result.err">
<td><h3 id="Controller_SpawnConsole_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SpawnConsoleError'>SpawnConsoleError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_SpawnConsole_Result.framework_err">
<td><h3 id="Controller_SpawnConsole_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SocketTunnel_OpenSocket_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SocketTunnel_OpenSocket_Result data-text="SocketTunnel_OpenSocket_Result"}
*Defined in [fuchsia.starnix.container/socket_tunnel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/socket_tunnel.fidl;l=15)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SocketTunnel_OpenSocket_Result.response">
<td><h3 id="SocketTunnel_OpenSocket_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SocketTunnel_OpenSocket_Response'>SocketTunnel_OpenSocket_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SocketTunnel_OpenSocket_Result.framework_err">
<td><h3 id="SocketTunnel_OpenSocket_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### SocketTunnelService {#SocketTunnelService data-text="SocketTunnelService"}

*Defined in [fuchsia.starnix.container/socket_tunnel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/socket_tunnel.fidl;l=23)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="socket_tunnel">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/socket_tunnel.fidl;l=24">socket_tunnel</a></td>
            <td>
                <code>fuchsia.starnix.container/SocketTunnel</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
