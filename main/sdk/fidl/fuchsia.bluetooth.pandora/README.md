<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.bluetooth.pandora

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## GrpcServerController {#GrpcServerController}
*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=24)*
<p>Controls the lifecycle of a gRPC server that implements the <a href="https://github.com/google/bt-test-interfaces">Pandora Bluetooth testing
interfaces</a>.</p>


### Start {#GrpcServerController.Start}

<p>Start Pandora interface gRPC server.</p>
<ul>
<li>request <code>port</code> is the Fuchsia port on which the gRPC server will listen.</li>
</ul>
<ul>
<li>error Returns <code>ALREADY_RUNNING</code> if a gRPC server is already running.</li>
<li>error Returns <code>FAILED</code> if there was an internal error starting the server.</li>
</ul>



#### Request {#GrpcServerController.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GrpcServerControllerStartRequest'>GrpcServerControllerStartRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#GrpcServerController.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GrpcServerController_Start_Result'>GrpcServerController_Start_Result</a></code>
            </td>
        </tr>
</table>

### Stop {#GrpcServerController.Stop}

<p>Stop gRPC server if running.</p>



#### Request {#GrpcServerController.Stop_Request}

&lt;EMPTY&gt;


#### Response {#GrpcServerController.Stop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GrpcServerController_Stop_Result'>GrpcServerController_Stop_Result</a></code>
            </td>
        </tr>
</table>

## RootcanalClientController {#RootcanalClientController}
*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=42)*
<p>Controls instances of bt-rootcanal, a tool that proxies HCI traffic between Fuchsia Bluetooth
and a <a href="https://github.com/google/rootcanal">Rootcanal</a> server.</p>


### Start {#RootcanalClientController.Start}

<p>Start bt-rootcanal if it is not already running.</p>
<ul>
<li>request <code>ip</code> is the IP address of the host running the Rootcanal server.</li>
<li>request <code>port</code> is the port on the host on which the Rootcanal server is listening.</li>
</ul>
<ul>
<li>error Returns <code>ALREADY_RUNNING</code> if bt-rootcanal is already running.</li>
<li>error Returns <code>INVALID_IP</code> if the IP address could not be parsed.</li>
<li>error Returns <code>CONNECTION_FAILED</code> if a connection to the Rootcanal server could not be
established.</li>
<li>error Returns <code>FAILED</code> if there was an internal error starting bt-rootcanal.</li>
</ul>



#### Request {#RootcanalClientController.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RootcanalClientControllerStartRequest'>RootcanalClientControllerStartRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#RootcanalClientController.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RootcanalClientController_Start_Result'>RootcanalClientController_Start_Result</a></code>
            </td>
        </tr>
</table>

### Stop {#RootcanalClientController.Stop}

<p>Stop bt-rootcanal if running.</p>



#### Request {#RootcanalClientController.Stop_Request}

&lt;EMPTY&gt;


#### Response {#RootcanalClientController.Stop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RootcanalClientController_Stop_Result'>RootcanalClientController_Stop_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### GrpcServerController_Start_Response  {#GrpcServerController_Start_Response data-text="GrpcServerController_Start_Response"}
*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=33)*

&lt;EMPTY&gt;

### GrpcServerController_Stop_Response  {#GrpcServerController_Stop_Response data-text="GrpcServerController_Stop_Response"}
*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=36)*

&lt;EMPTY&gt;

### RootcanalClientController_Start_Response  {#RootcanalClientController_Start_Response data-text="RootcanalClientController_Start_Response"}
*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=56)*

&lt;EMPTY&gt;

### RootcanalClientController_Stop_Response  {#RootcanalClientController_Stop_Response data-text="RootcanalClientController_Stop_Response"}
*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=59)*

&lt;EMPTY&gt;


## **ENUMS**

### ServiceError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ServiceError data-text="ServiceError"}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=7)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ServiceError.ALREADY_RUNNING">
<td><h3 id="ServiceError.ALREADY_RUNNING" class="add-link hide-from-toc">ALREADY_RUNNING</h3></td>
            <td><code>1</code></td>
            <td><p>The requested component was already running.</p>
</td>
        </tr>
        <tr id="ServiceError.INVALID_IP">
<td><h3 id="ServiceError.INVALID_IP" class="add-link hide-from-toc">INVALID_IP</h3></td>
            <td><code>2</code></td>
            <td><p>The provided IP address could not be parsed.</p>
</td>
        </tr>
        <tr id="ServiceError.CONNECTION_FAILED">
<td><h3 id="ServiceError.CONNECTION_FAILED" class="add-link hide-from-toc">CONNECTION_FAILED</h3></td>
            <td><code>3</code></td>
            <td><p>A connection could not be established to the provided address.</p>
</td>
        </tr>
        <tr id="ServiceError.FAILED">
<td><h3 id="ServiceError.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>4</code></td>
            <td><p>The request failed internally.</p>
</td>
        </tr>
</table>


## **TABLES**

### GrpcServerControllerStartRequest  {#GrpcServerControllerStartRequest data-text="GrpcServerControllerStartRequest"}


*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=31)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GrpcServerControllerStartRequest.port">
<td><h3 id="GrpcServerControllerStartRequest.port" class="add-link hide-from-toc">1</h3></td>
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
</table>

### RootcanalClientControllerStartRequest  {#RootcanalClientControllerStartRequest data-text="RootcanalClientControllerStartRequest"}


*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=53)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RootcanalClientControllerStartRequest.ip">
<td><h3 id="RootcanalClientControllerStartRequest.ip" class="add-link hide-from-toc">1</h3></td>
            <td><code>ip</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
        </tr>
        <tr id="RootcanalClientControllerStartRequest.port">
<td><h3 id="RootcanalClientControllerStartRequest.port" class="add-link hide-from-toc">2</h3></td>
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### GrpcServerController_Start_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GrpcServerController_Start_Result data-text="GrpcServerController_Start_Result"}
*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=33)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GrpcServerController_Start_Result.response">
<td><h3 id="GrpcServerController_Start_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GrpcServerController_Start_Response'>GrpcServerController_Start_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GrpcServerController_Start_Result.err">
<td><h3 id="GrpcServerController_Start_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ServiceError'>ServiceError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GrpcServerController_Start_Result.framework_err">
<td><h3 id="GrpcServerController_Start_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### GrpcServerController_Stop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GrpcServerController_Stop_Result data-text="GrpcServerController_Stop_Result"}
*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=36)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GrpcServerController_Stop_Result.response">
<td><h3 id="GrpcServerController_Stop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GrpcServerController_Stop_Response'>GrpcServerController_Stop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GrpcServerController_Stop_Result.">
<td><h3 id="GrpcServerController_Stop_Result." class="add-link hide-from-toc">2</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
        <tr id="GrpcServerController_Stop_Result.framework_err">
<td><h3 id="GrpcServerController_Stop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RootcanalClientController_Start_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RootcanalClientController_Start_Result data-text="RootcanalClientController_Start_Result"}
*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=56)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RootcanalClientController_Start_Result.response">
<td><h3 id="RootcanalClientController_Start_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RootcanalClientController_Start_Response'>RootcanalClientController_Start_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RootcanalClientController_Start_Result.err">
<td><h3 id="RootcanalClientController_Start_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ServiceError'>ServiceError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RootcanalClientController_Start_Result.framework_err">
<td><h3 id="RootcanalClientController_Start_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RootcanalClientController_Stop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RootcanalClientController_Stop_Result data-text="RootcanalClientController_Stop_Result"}
*Defined in [fuchsia.bluetooth.pandora/pandora.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.pandora/pandora.fidl;l=59)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RootcanalClientController_Stop_Result.response">
<td><h3 id="RootcanalClientController_Stop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RootcanalClientController_Stop_Response'>RootcanalClientController_Stop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RootcanalClientController_Stop_Result.">
<td><h3 id="RootcanalClientController_Stop_Result." class="add-link hide-from-toc">2</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
        <tr id="RootcanalClientController_Stop_Result.framework_err">
<td><h3 id="RootcanalClientController_Stop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



