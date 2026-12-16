<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.starnix.container

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>


## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=32)*


### ClearSyscallLogFilters {#Controller.ClearSyscallLogFilters}

<p>Clears all syscall log filters.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Controller.ClearSyscallLogFilters_Request}

&lt;EMPTY&gt;


#### Response {#Controller.ClearSyscallLogFilters_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_ClearSyscallLogFilters_Result'>Controller_ClearSyscallLogFilters_Result</a></code>
            </td>
        </tr>
</table>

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

### SendSignal {#Controller.SendSignal}

<p>Sends the provided signal to the process with the given pid.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Controller.SendSignal_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ControllerSendSignalRequest'>ControllerSendSignalRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Controller.SendSignal_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_SendSignal_Result'>Controller_SendSignal_Result</a></code>
            </td>
        </tr>
</table>

### SetSyscallLogFilter {#Controller.SetSyscallLogFilter}

<p>Sets a filter to log syscalls at INFO level for processes matching <code>process_name</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Controller.SetSyscallLogFilter_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ControllerSetSyscallLogFilterRequest'>ControllerSetSyscallLogFilterRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Controller.SetSyscallLogFilter_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_SetSyscallLogFilter_Result'>Controller_SetSyscallLogFilter_Result</a></code>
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


## Info {#Info}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=113)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetJobKoid {#Info.GetJobKoid}

<p>Returns the Zircon job KOID of the container.</p>



#### Request {#Info.GetJobKoid_Request}

&lt;EMPTY&gt;


#### Response {#Info.GetJobKoid_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Info_GetJobKoid_Result'>Info_GetJobKoid_Result</a></code>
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

### Controller_ClearSyscallLogFilters_Response  {#Controller_ClearSyscallLogFilters_Response data-text="Controller_ClearSyscallLogFilters_Response"}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=85)*

&lt;EMPTY&gt;

### Controller_SendSignal_Response  {#Controller_SendSignal_Response data-text="Controller_SendSignal_Response"}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=73)*

&lt;EMPTY&gt;

### Controller_SetSyscallLogFilter_Response  {#Controller_SetSyscallLogFilter_Response data-text="Controller_SetSyscallLogFilter_Response"}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=80)*

&lt;EMPTY&gt;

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

### SetSyscallLogFilterError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SetSyscallLogFilterError data-text="SetSyscallLogFilterError"}
Type: <code>uint32</code>

*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=89)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SetSyscallLogFilterError.MISSING_PROCESS_NAME">
<td><h3 id="SetSyscallLogFilterError.MISSING_PROCESS_NAME" class="add-link hide-from-toc">MISSING_PROCESS_NAME</h3></td>
            <td><code>1</code></td>
            <td><p>The process name was missing in the request.</p>
</td>
        </tr>
</table>

### SignalError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SignalError data-text="SignalError"}
Type: <code>uint32</code>

*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=95)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SignalError.INVALID_TARGET">
<td><h3 id="SignalError.INVALID_TARGET" class="add-link hide-from-toc">INVALID_TARGET</h3></td>
            <td><code>1</code></td>
            <td><p>Invalid target process.</p>
</td>
        </tr>
        <tr id="SignalError.INVALID_SIGNAL">
<td><h3 id="SignalError.INVALID_SIGNAL" class="add-link hide-from-toc">INVALID_SIGNAL</h3></td>
            <td><code>2</code></td>
            <td><p>Invalid signal.</p>
</td>
        </tr>
</table>

### SpawnConsoleError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SpawnConsoleError data-text="SpawnConsoleError"}
Type: <code>uint32</code>

*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=103)*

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

### ControllerSendSignalRequest  {#ControllerSendSignalRequest data-text="ControllerSendSignalRequest"}


*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=70)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControllerSendSignalRequest.pid">
<td><h3 id="ControllerSendSignalRequest.pid" class="add-link hide-from-toc">1</h3></td>
            <td><code>pid</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr>
        <tr id="ControllerSendSignalRequest.signal">
<td><h3 id="ControllerSendSignalRequest.signal" class="add-link hide-from-toc">2</h3></td>
            <td><code>signal</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### ControllerSetSyscallLogFilterRequest  {#ControllerSetSyscallLogFilterRequest data-text="ControllerSetSyscallLogFilterRequest"}


*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=77)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ControllerSetSyscallLogFilterRequest.process_name">
<td><h3 id="ControllerSetSyscallLogFilterRequest.process_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>process_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The process name (or substring) to match.</p>
</td>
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

### Info_GetJobKoid_Response  {#Info_GetJobKoid_Response data-text="Info_GetJobKoid_Response"}


*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=115)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Info_GetJobKoid_Response.koid">
<td><h3 id="Info_GetJobKoid_Response.koid" class="add-link hide-from-toc">1</h3></td>
            <td><code>koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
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

### Controller_ClearSyscallLogFilters_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_ClearSyscallLogFilters_Result data-text="Controller_ClearSyscallLogFilters_Result"}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=85)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_ClearSyscallLogFilters_Result.response">
<td><h3 id="Controller_ClearSyscallLogFilters_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_ClearSyscallLogFilters_Response'>Controller_ClearSyscallLogFilters_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_ClearSyscallLogFilters_Result.framework_err">
<td><h3 id="Controller_ClearSyscallLogFilters_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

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

### Controller_SendSignal_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_SendSignal_Result data-text="Controller_SendSignal_Result"}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=73)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_SendSignal_Result.response">
<td><h3 id="Controller_SendSignal_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_SendSignal_Response'>Controller_SendSignal_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_SendSignal_Result.err">
<td><h3 id="Controller_SendSignal_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SignalError'>SignalError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_SendSignal_Result.framework_err">
<td><h3 id="Controller_SendSignal_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_SetSyscallLogFilter_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_SetSyscallLogFilter_Result data-text="Controller_SetSyscallLogFilter_Result"}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=80)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_SetSyscallLogFilter_Result.response">
<td><h3 id="Controller_SetSyscallLogFilter_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_SetSyscallLogFilter_Response'>Controller_SetSyscallLogFilter_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_SetSyscallLogFilter_Result.err">
<td><h3 id="Controller_SetSyscallLogFilter_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SetSyscallLogFilterError'>SetSyscallLogFilterError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_SetSyscallLogFilter_Result.framework_err">
<td><h3 id="Controller_SetSyscallLogFilter_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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

### Info_GetJobKoid_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Info_GetJobKoid_Result data-text="Info_GetJobKoid_Result"}
*Defined in [fuchsia.starnix.container/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.container/controller.fidl;l=115)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Info_GetJobKoid_Result.response">
<td><h3 id="Info_GetJobKoid_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Info_GetJobKoid_Response'>Info_GetJobKoid_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Info_GetJobKoid_Result.framework_err">
<td><h3 id="Info_GetJobKoid_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



