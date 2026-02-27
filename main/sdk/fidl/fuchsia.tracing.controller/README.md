<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.tracing.controller

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>


## **PROTOCOLS**

## Provisioner {#Provisioner}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=163)*
<p>The provisioner interface used to initialize a trace Session, that can
then be started and stopped.</p>
<p>The provisioner is required to start a trace Session and bind the control
to the client. It can also perform tasks like getting the list of registered
providers and known categories, which can be performed without a existing
trace Session.</p>


### GetKnownCategories {#Provisioner.GetKnownCategories}




#### Request {#Provisioner.GetKnownCategories_Request}

&lt;EMPTY&gt;


#### Response {#Provisioner.GetKnownCategories_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Provisioner_GetKnownCategories_Result'>Provisioner_GetKnownCategories_Result</a></code>
            </td>
        </tr>
</table>

### GetProviders {#Provisioner.GetProviders}

<p>Return the set of registered providers.</p>



#### Request {#Provisioner.GetProviders_Request}

&lt;EMPTY&gt;


#### Response {#Provisioner.GetProviders_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Provisioner_GetProviders_Result'>Provisioner_GetProviders_Result</a></code>
            </td>
        </tr>
</table>

### InitializeTracing {#Provisioner.InitializeTracing}

<p>Requests to initialize tracing with the specified <code>config</code>.</p>
<p>A bad request will terminate the connection.</p>
<p>Dropping the socket connection will abort and terminate the
existing trace Session.</p>
<p>The trace controller emits trace data to <code>output</code> as a sequence of
binary formatted trace records.  Traces obtained from different providers
are delimited by metadata records within the stream.</p>



#### Request {#Provisioner.InitializeTracing_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#Session'>Session</a></code>
            </td>
        </tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#TraceConfig'>TraceConfig</a></code>
            </td>
        </tr>
        <tr>
            <td><code>output</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
</table>


## Session {#Session}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=256)*
<p>The session interface used by the trace tool to start/stop/terminate a trace Session.</p>
<p>The trace Session may lightly validate the structure of
trace records as it copies them from trace buffers into the output.
In particular, it may verify the size of each record header to ensure
that the framing of trace records in the data stream is maintained.</p>
<p>The trace Session does not validate the contents of the trace records
themselves.  For example, it does not try to check argument lengths in
events.  This ensures that the trace format can be extended without needing
to modify the trace Session.</p>
<p>The trace Session must be initialized from the provisioner. It can then be
used to start/stop tracing as many times as needed. Dropping the Session
will terminate tracing.</p>


### FlushBuffers {#Session.FlushBuffers}

<p>Requests to flush of all tracing buffers into the provided socket.</p>
<p>Normally streaming mode only sends data once it has enough data to
require a buffer swap and data flush. This produces fewer, but larger
and bursty data transfers.</p>
<p>Some clients may want more regular smaller data transfers. These clients
may instead manually invoke FlushBuffers whenever they are ready for
data.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Session.FlushBuffers_Request}

&lt;EMPTY&gt;


#### Response {#Session.FlushBuffers_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Session_FlushBuffers_Result'>Session_FlushBuffers_Result</a></code>
            </td>
        </tr>
</table>

### OnSessionStateChange {#Session.OnSessionStateChange}

<p>Event sent when the Session state changes.</p>




#### Response {#Session.OnSessionStateChange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#SessionState'>SessionState</a></code>
            </td>
        </tr>
</table>

### StartTracing {#Session.StartTracing}

<p>Requests to start tracing with the specified <code>options</code>.</p>
<p>If tracing has already started then the request is ignored,
except to send back an error code.</p>
<p>The trace Session acknowledges the request when all
registered providers have been started or after
<code>TraceConfig.start_timeout_milliseconds</code> milliseconds.
One useful reason for the has-started acknowledgement is that the
trace program can start a program to trace knowing that all the
providers are started.</p>



#### Request {#Session.StartTracing_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StartOptions'>StartOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Session.StartTracing_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Session_StartTracing_Result'>Session_StartTracing_Result</a></code>
            </td>
        </tr>
</table>

### StopTracing {#Session.StopTracing}

<p>Requests to stop tracing.</p>
<p>If tracing has already stopped then this does nothing.
Returning a result lets callers know when it's ok to, for example,
start tracing again.</p>



#### Request {#Session.StopTracing_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StopOptions'>StopOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Session.StopTracing_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Session_StopTracing_Result'>Session_StopTracing_Result</a></code>
            </td>
        </tr>
</table>

### WatchAlert {#Session.WatchAlert}

<p>Returns the next alert when it arrives.</p>
<p>Alerts received by the Session are queued until a WatchAlert
request is received. Alerts are sent to the caller in the order
they were received.</p>
<p>WatchAlert requests are also queued until an alert is received
and the requests are serviced in the order they were received.</p>



#### Request {#Session.WatchAlert_Request}

&lt;EMPTY&gt;


#### Response {#Session.WatchAlert_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Session_WatchAlert_Result'>Session_WatchAlert_Result</a></code>
            </td>
        </tr>
</table>

## SessionManager {#SessionManager}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=193)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>


### AbortTraceSession {#SessionManager.AbortTraceSession}

<p>Aborts an ongoing trace session without saving results.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>



#### Request {#SessionManager.AbortTraceSession_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>task_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#SessionManager.AbortTraceSession_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SessionManager_AbortTraceSession_Result'>SessionManager_AbortTraceSession_Result</a></code>
            </td>
        </tr>
</table>

### EndTraceSession {#SessionManager.EndTraceSession}

<p>Ends the trace session.
If task_id is non-zero, then only the trace task with the given id is checked.
Note: Currently there is only 1 trace task active at a time, so the task_id is of
little value at this time.</p>



#### Request {#SessionManager.EndTraceSession_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>task_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>output</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
</table>


#### Response {#SessionManager.EndTraceSession_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SessionManager_EndTraceSession_Result'>SessionManager_EndTraceSession_Result</a></code>
            </td>
        </tr>
</table>

### GetKnownCategories {#SessionManager.GetKnownCategories}

<p>Gets the known categories.</p>



#### Request {#SessionManager.GetKnownCategories_Request}

&lt;EMPTY&gt;


#### Response {#SessionManager.GetKnownCategories_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SessionManager_GetKnownCategories_Result'>SessionManager_GetKnownCategories_Result</a></code>
            </td>
        </tr>
</table>

### GetProviders {#SessionManager.GetProviders}

<p>Return the set of registered providers.</p>



#### Request {#SessionManager.GetProviders_Request}

&lt;EMPTY&gt;


#### Response {#SessionManager.GetProviders_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SessionManager_GetProviders_Result'>SessionManager_GetProviders_Result</a></code>
            </td>
        </tr>
</table>

### StartTraceSession {#SessionManager.StartTraceSession}

<p>Starts a Trace session.</p>



#### Request {#SessionManager.StartTraceSession_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#TraceConfig'>TraceConfig</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#TraceOptions'>TraceOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#SessionManager.StartTraceSession_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SessionManager_StartTraceSession_Result'>SessionManager_StartTraceSession_Result</a></code>
            </td>
        </tr>
</table>

### StartTraceSessionOnBoot {#SessionManager.StartTraceSessionOnBoot}

<p>Configure a Trace session to start when the component starts.</p>



#### Request {#SessionManager.StartTraceSessionOnBoot_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#TraceConfig'>TraceConfig</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#TraceOptions'>TraceOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#SessionManager.StartTraceSessionOnBoot_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SessionManager_StartTraceSessionOnBoot_Result'>SessionManager_StartTraceSessionOnBoot_Result</a></code>
            </td>
        </tr>
</table>

### Status {#SessionManager.Status}

<p>Returns the status of the current trace session.</p>



#### Request {#SessionManager.Status_Request}

&lt;EMPTY&gt;


#### Response {#SessionManager.Status_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SessionManager_Status_Result'>SessionManager_Status_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Provisioner_GetKnownCategories_Response  {#Provisioner_GetKnownCategories_Response data-text="Provisioner_GetKnownCategories_Response"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=186)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Provisioner_GetKnownCategories_Response.categories">
            <td><code>categories</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#KnownCategory'>KnownCategory</a>&gt;:5000</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Provisioner_GetProviders_Response  {#Provisioner_GetProviders_Response data-text="Provisioner_GetProviders_Response"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=181)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Provisioner_GetProviders_Response.providers">
            <td><code>providers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProviderInfo'>ProviderInfo</a>&gt;:100</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SessionManager_AbortTraceSession_Response  {#SessionManager_AbortTraceSession_Response data-text="SessionManager_AbortTraceSession_Response"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=235)*

&lt;EMPTY&gt;

### SessionManager_EndTraceSession_Response  {#SessionManager_EndTraceSession_Response data-text="SessionManager_EndTraceSession_Response"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=226)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SessionManager_EndTraceSession_Response.options">
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#TraceOptions'>TraceOptions</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SessionManager_EndTraceSession_Response.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StopResult'>StopResult</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SessionManager_GetKnownCategories_Response  {#SessionManager_GetKnownCategories_Response data-text="SessionManager_GetKnownCategories_Response"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=201)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SessionManager_GetKnownCategories_Response.categories">
            <td><code>categories</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#KnownCategory'>KnownCategory</a>&gt;:5000</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SessionManager_GetProviders_Response  {#SessionManager_GetProviders_Response data-text="SessionManager_GetProviders_Response"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=196)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SessionManager_GetProviders_Response.providers">
            <td><code>providers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProviderInfo'>ProviderInfo</a>&gt;:100</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SessionManager_StartTraceSessionOnBoot_Response  {#SessionManager_StartTraceSessionOnBoot_Response data-text="SessionManager_StartTraceSessionOnBoot_Response"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=217)*

&lt;EMPTY&gt;

### SessionManager_StartTraceSession_Response  {#SessionManager_StartTraceSession_Response data-text="SessionManager_StartTraceSession_Response"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=209)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SessionManager_StartTraceSession_Response.task_id">
            <td><code>task_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Session_FlushBuffers_Response  {#Session_FlushBuffers_Response data-text="Session_FlushBuffers_Response"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=304)*

&lt;EMPTY&gt;

### Session_StartTracing_Response  {#Session_StartTracing_Response data-text="Session_StartTracing_Response"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=268)*

&lt;EMPTY&gt;

### Session_WatchAlert_Response  {#Session_WatchAlert_Response data-text="Session_WatchAlert_Response"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=285)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Session_WatchAlert_Response.alert_name">
            <td><code>alert_name</code></td>
            <td>
                <code><a class='link' href='#AlertName'>AlertName</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### Action [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Action data-text="Action"}
Type: <code>uint32</code>

*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=56)*
<p>An action to be preformed on this trace. Used as part of a Trigger.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Action.TERMINATE">
<td><h3 id="Action.TERMINATE" class="add-link hide-from-toc">TERMINATE</h3></td>
            <td><code>1</code></td>
            <td><p>Terminates the active trace.</p>
</td>
        </tr>
</table>

### CompressionType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CompressionType data-text="CompressionType"}
Type: <code>uint32</code>

*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=102)*
<p>The compression algorithm to use for the trace data.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CompressionType.NONE">
<td><h3 id="CompressionType.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td><p>No compression.</p>
</td>
        </tr>
        <tr id="CompressionType.ZSTD">
<td><h3 id="CompressionType.ZSTD" class="add-link hide-from-toc">ZSTD</h3></td>
            <td><code>1</code></td>
            <td><p>Zstd compression.</p>
</td>
        </tr>
</table>

### FlushError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FlushError data-text="FlushError"}
Type: <code>uint32</code>

*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=395)*
<p>Error codes from Flush operations.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FlushError.NOT_INITIALIZED">
<td><h3 id="FlushError.NOT_INITIALIZED" class="add-link hide-from-toc">NOT_INITIALIZED</h3></td>
            <td><code>1</code></td>
            <td><p>Trace controller is unavailable. Nothing to flush.</p>
</td>
        </tr>
        <tr id="FlushError.NOT_STARTED">
<td><h3 id="FlushError.NOT_STARTED" class="add-link hide-from-toc">NOT_STARTED</h3></td>
            <td><code>2</code></td>
            <td><p>Tracing has not started or is currently stoppped.</p>
</td>
        </tr>
        <tr id="FlushError.ABORTED">
<td><h3 id="FlushError.ABORTED" class="add-link hide-from-toc">ABORTED</h3></td>
            <td><code>3</code></td>
            <td><p>Tracing aborted due to error.</p>
</td>
        </tr>
</table>

### RecordingError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RecordingError data-text="RecordingError"}
Type: <code>uint32</code>

*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=22)*
<p>This covers errors from using the <code>Tracing</code> protocol (specifically
trace recording errors).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RecordingError.TARGET_PROXY_OPEN">
<td><h3 id="RecordingError.TARGET_PROXY_OPEN" class="add-link hide-from-toc">TARGET_PROXY_OPEN</h3></td>
            <td><code>0</code></td>
            <td><p>Error encountered when opening the proxy to the target.</p>
</td>
        </tr>
        <tr id="RecordingError.RECORDING_START">
<td><h3 id="RecordingError.RECORDING_START" class="add-link hide-from-toc">RECORDING_START</h3></td>
            <td><code>1</code></td>
            <td><p>This is a general error when starting a trace.</p>
</td>
        </tr>
        <tr id="RecordingError.RECORDING_ALREADY_STARTED">
<td><h3 id="RecordingError.RECORDING_ALREADY_STARTED" class="add-link hide-from-toc">RECORDING_ALREADY_STARTED</h3></td>
            <td><code>2</code></td>
            <td><p>An error encountered if a trace recording has already been started
for a given Fuchsia target.</p>
</td>
        </tr>
        <tr id="RecordingError.RECORDING_STOP">
<td><h3 id="RecordingError.RECORDING_STOP" class="add-link hide-from-toc">RECORDING_STOP</h3></td>
            <td><code>3</code></td>
            <td><p>An error encountered when attempting to stop a trace. This causes an
immediate termination of the client channel, so the user should not
attempt to run <code>StopRecording</code> again.</p>
</td>
        </tr>
        <tr id="RecordingError.DUPLICATE_TRACE_FILE">
<td><h3 id="RecordingError.DUPLICATE_TRACE_FILE" class="add-link hide-from-toc">DUPLICATE_TRACE_FILE</h3></td>
            <td><code>4</code></td>
            <td><p>Error for when a trace file is already being written to by the tracing
service.</p>
</td>
        </tr>
        <tr id="RecordingError.NO_SUCH_TRACE_FILE">
<td><h3 id="RecordingError.NO_SUCH_TRACE_FILE" class="add-link hide-from-toc">NO_SUCH_TRACE_FILE</h3></td>
            <td><code>5</code></td>
            <td><p>When attempting to stop a trace, there were no active traces found for
the given lookup name.</p>
</td>
        </tr>
        <tr id="RecordingError.NO_SUCH_TARGET">
<td><h3 id="RecordingError.NO_SUCH_TARGET" class="add-link hide-from-toc">NO_SUCH_TARGET</h3></td>
            <td><code>6</code></td>
            <td><p>No targets were found matching the query.</p>
</td>
        </tr>
        <tr id="RecordingError.DISCONNECTED_TARGET">
<td><h3 id="RecordingError.DISCONNECTED_TARGET" class="add-link hide-from-toc">DISCONNECTED_TARGET</h3></td>
            <td><code>7</code></td>
            <td><p>The query matched a target that is not connected to the Daemon's FIDL
channels.</p>
</td>
        </tr>
</table>

### SessionState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SessionState data-text="SessionState"}
Type: <code>uint32</code>

*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=135)*
<p>The state of the tracing session.
A &quot;session&quot; is everything between <code>Initialize</code> and <code>Terminate</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SessionState.READY">
<td><h3 id="SessionState.READY" class="add-link hide-from-toc">READY</h3></td>
            <td><code>1</code></td>
            <td><p>The tracing system is ready for a new session.
There can be only one session at a time.</p>
</td>
        </tr>
        <tr id="SessionState.INITIALIZED">
<td><h3 id="SessionState.INITIALIZED" class="add-link hide-from-toc">INITIALIZED</h3></td>
            <td><code>2</code></td>
            <td><p>A new tracing session has been initialized.</p>
</td>
        </tr>
        <tr id="SessionState.STARTING">
<td><h3 id="SessionState.STARTING" class="add-link hide-from-toc">STARTING</h3></td>
            <td><code>3</code></td>
            <td><p>Tracing is in the midst of starting.</p>
</td>
        </tr>
        <tr id="SessionState.STARTED">
<td><h3 id="SessionState.STARTED" class="add-link hide-from-toc">STARTED</h3></td>
            <td><code>4</code></td>
            <td><p>Tracing has started.</p>
</td>
        </tr>
        <tr id="SessionState.STOPPING">
<td><h3 id="SessionState.STOPPING" class="add-link hide-from-toc">STOPPING</h3></td>
            <td><code>5</code></td>
            <td><p>Tracing is in the midst of being stopped.</p>
</td>
        </tr>
        <tr id="SessionState.STOPPED">
<td><h3 id="SessionState.STOPPED" class="add-link hide-from-toc">STOPPED</h3></td>
            <td><code>6</code></td>
            <td><p>Tracing has fully stopped.</p>
</td>
        </tr>
        <tr id="SessionState.TERMINATING">
<td><h3 id="SessionState.TERMINATING" class="add-link hide-from-toc">TERMINATING</h3></td>
            <td><code>7</code></td>
            <td><p>Tracing is in the midst of being terminated.
Once the system has completely terminated the session it goes back
to the READY state.</p>
</td>
        </tr>
</table>

### StartError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StartError data-text="StartError"}
Type: <code>uint32</code>

*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=372)*
<p>Error codes from Start operations.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StartError.NOT_INITIALIZED">
<td><h3 id="StartError.NOT_INITIALIZED" class="add-link hide-from-toc">NOT_INITIALIZED</h3></td>
            <td><code>1</code></td>
            <td><p>Tracing hasn't been initialized, not ready to start.</p>
</td>
        </tr>
        <tr id="StartError.ALREADY_STARTED">
<td><h3 id="StartError.ALREADY_STARTED" class="add-link hide-from-toc">ALREADY_STARTED</h3></td>
            <td><code>2</code></td>
            <td><p>Tracing has already been started.</p>
</td>
        </tr>
        <tr id="StartError.STOPPING">
<td><h3 id="StartError.STOPPING" class="add-link hide-from-toc">STOPPING</h3></td>
            <td><code>3</code></td>
            <td><p>Tracing is currently being stopped.</p>
</td>
        </tr>
        <tr id="StartError.TERMINATING">
<td><h3 id="StartError.TERMINATING" class="add-link hide-from-toc">TERMINATING</h3></td>
            <td><code>4</code></td>
            <td><p>Tracing is currently being terminated.</p>
</td>
        </tr>
</table>

### StopError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StopError data-text="StopError"}
Type: <code>uint32</code>

*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=384)*
<p>Error codes from Stop operations.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StopError.NOT_INITIALIZED">
<td><h3 id="StopError.NOT_INITIALIZED" class="add-link hide-from-toc">NOT_INITIALIZED</h3></td>
            <td><code>1</code></td>
            <td><p>Trace controller is unavailable. Nothing to stop.</p>
</td>
        </tr>
        <tr id="StopError.NOT_STARTED">
<td><h3 id="StopError.NOT_STARTED" class="add-link hide-from-toc">NOT_STARTED</h3></td>
            <td><code>2</code></td>
            <td><p>Tracing has not started or is currently stoppped.</p>
</td>
        </tr>
        <tr id="StopError.ABORTED">
<td><h3 id="StopError.ABORTED" class="add-link hide-from-toc">ABORTED</h3></td>
            <td><code>3</code></td>
            <td><p>Tracing aborted due to error.</p>
</td>
        </tr>
</table>


## **TABLES**

### FxtVersion  {#FxtVersion data-text="FxtVersion"}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=448)*
<p>Version of trace record format.</p>
<p>Default to the latest available version, which is currently 0.1.</p>
<p>More information about the format of trace records can be found here:
https://fuchsia.dev/fuchsia-src/reference/tracing/trace-format</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FxtVersion.major">
<td><h3 id="FxtVersion.major" class="add-link hide-from-toc">1</h3></td>
            <td><code>major</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Defaults to 0.</p>
</td>
        </tr>
        <tr id="FxtVersion.minor">
<td><h3 id="FxtVersion.minor" class="add-link hide-from-toc">2</h3></td>
            <td><code>minor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Defaults to 1</p>
</td>
        </tr>
</table>

### ProviderInfo  {#ProviderInfo data-text="ProviderInfo"}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=431)*
<p>Result of <code>GetProviders</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProviderInfo.id">
<td><h3 id="ProviderInfo.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#ProviderId'>ProviderId</a></code>
            </td>
            <td><p>The provider's ID, assigned by trace-manager.</p>
</td>
        </tr>
        <tr id="ProviderInfo.pid">
<td><h3 id="ProviderInfo.pid" class="add-link hide-from-toc">2</h3></td>
            <td><code>pid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>The provider's pid.</p>
</td>
        </tr>
        <tr id="ProviderInfo.name">
<td><h3 id="ProviderInfo.name" class="add-link hide-from-toc">3</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#ProviderName'>ProviderName</a></code>
            </td>
            <td><p>The name of the provider.</p>
</td>
        </tr>
</table>

### ProviderSpec  {#ProviderSpec data-text="ProviderSpec"}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=308)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProviderSpec.name">
<td><h3 id="ProviderSpec.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#ProviderName'>ProviderName</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProviderSpec.buffer_size_megabytes_hint">
<td><h3 id="ProviderSpec.buffer_size_megabytes_hint" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffer_size_megabytes_hint</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="ProviderSpec.categories">
<td><h3 id="ProviderSpec.categories" class="add-link hide-from-toc">3</h3></td>
            <td><code>categories</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#EnabledCategoryList'>EnabledCategoryList</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ProviderStats  {#ProviderStats data-text="ProviderStats"}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=356)*
<p>Statistics data per provider collected over the course of the tracing session</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProviderStats.name">
<td><h3 id="ProviderStats.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#ProviderName'>ProviderName</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProviderStats.pid">
<td><h3 id="ProviderStats.pid" class="add-link hide-from-toc">2</h3></td>
            <td><code>pid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProviderStats.buffering_mode">
<td><h3 id="ProviderStats.buffering_mode" class="add-link hide-from-toc">3</h3></td>
            <td><code>buffering_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#BufferingMode'>BufferingMode</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProviderStats.buffer_wrapped_count">
<td><h3 id="ProviderStats.buffer_wrapped_count" class="add-link hide-from-toc">4</h3></td>
            <td><code>buffer_wrapped_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="ProviderStats.records_dropped">
<td><h3 id="ProviderStats.records_dropped" class="add-link hide-from-toc">5</h3></td>
            <td><code>records_dropped</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="ProviderStats.percentage_durable_buffer_used">
<td><h3 id="ProviderStats.percentage_durable_buffer_used" class="add-link hide-from-toc">6</h3></td>
            <td><code>percentage_durable_buffer_used</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
        </tr>
        <tr id="ProviderStats.non_durable_bytes_written">
<td><h3 id="ProviderStats.non_durable_bytes_written" class="add-link hide-from-toc">7</h3></td>
            <td><code>non_durable_bytes_written</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### StartOptions  {#StartOptions data-text="StartOptions"}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=405)*
<p>Additional options to control trace data collection.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StartOptions.buffer_disposition">
<td><h3 id="StartOptions.buffer_disposition" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffer_disposition</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#BufferDisposition'>BufferDisposition</a></code>
            </td>
            <td><p>Whether and how to clear the buffer when starting data collection.
This allows, for example, multiple Start/Stop trace runs to be
collected in the same buffer.</p>
<p>If the preceding <code>Stop()</code> request had <code>save_after_stopped=true</code>
then this value is overridden to CLEAR_ENTIRE_BUFFER to avoid
duplicate data being saved.</p>
</td>
        </tr>
        <tr id="StartOptions.additional_categories">
<td><h3 id="StartOptions.additional_categories" class="add-link hide-from-toc">2</h3></td>
            <td><code>additional_categories</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#EnabledCategoryList'>EnabledCategoryList</a></code>
            </td>
            <td><p>The trace categories to add to the initial set provided in
<code>TraceConfig</code>. If the combined number of categories goes over the
limit then the extra categories past the limit are discarded.</p>
</td>
        </tr>
</table>

### StopOptions  {#StopOptions data-text="StopOptions"}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=422)*
<p>Additional options to control stopping of a trace.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StopOptions.write_results">
<td><h3 id="StopOptions.write_results" class="add-link hide-from-toc">1</h3></td>
            <td><code>write_results</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true then write all collected data after tracing has stopped.
This is useful in situations where one wants to clear the buffer
before starting the next trace, without having to first terminate the
trace and start a new one.</p>
</td>
        </tr>
</table>

### StopResult  {#StopResult data-text="StopResult"}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=367)*
<p>Result of a terminate request.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StopResult.provider_stats">
<td><h3 id="StopResult.provider_stats" class="add-link hide-from-toc">1</h3></td>
            <td><code>provider_stats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProviderStats'>ProviderStats</a>&gt;:100</code>
            </td>
            <td></td>
        </tr>
</table>

### TraceConfig  {#TraceConfig data-text="TraceConfig"}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=315)*
<p>Provides options for the trace.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TraceConfig.categories">
<td><h3 id="TraceConfig.categories" class="add-link hide-from-toc">1</h3></td>
            <td><code>categories</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#EnabledCategoryList'>EnabledCategoryList</a></code>
            </td>
            <td><p>The trace categories to record. Prefix wildcards, such as 'kernel:<em>' and
'</em>' are supported.</p>
</td>
        </tr>
        <tr id="TraceConfig.buffer_size_megabytes_hint">
<td><h3 id="TraceConfig.buffer_size_megabytes_hint" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffer_size_megabytes_hint</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Suggested size of trace buffer which each provider should receive.</p>
</td>
        </tr>
        <tr id="TraceConfig.start_timeout_milliseconds">
<td><h3 id="TraceConfig.start_timeout_milliseconds" class="add-link hide-from-toc">3</h3></td>
            <td><code>start_timeout_milliseconds</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Acknowledge start request after at most <code>start_timeout_milliseconds</code>.</p>
</td>
        </tr>
        <tr id="TraceConfig.buffering_mode">
<td><h3 id="TraceConfig.buffering_mode" class="add-link hide-from-toc">4</h3></td>
            <td><code>buffering_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#BufferingMode'>BufferingMode</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TraceConfig.provider_specs">
<td><h3 id="TraceConfig.provider_specs" class="add-link hide-from-toc">5</h3></td>
            <td><code>provider_specs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProviderSpec'>ProviderSpec</a>&gt;:100</code>
            </td>
            <td><p>Overrides for particular providers.</p>
</td>
        </tr>
        <tr id="TraceConfig.version">
<td><h3 id="TraceConfig.version" class="add-link hide-from-toc">6</h3></td>
            <td><code>version</code></td>
            <td>
                <code><a class='link' href='#FxtVersion'>FxtVersion</a></code>
            </td>
            <td><p>Maximum trace format version supported byt the client.
If not set, this defaults to the latest available trace format version.</p>
</td>
        </tr>
        <tr id="TraceConfig.defer_transfer">
<td><h3 id="TraceConfig.defer_transfer" class="add-link hide-from-toc">7</h3></td>
            <td><code>defer_transfer</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When true, the session will buffer the trace within the
fuchsia.tracing.controller server and only send the trace over the
output socket to the client once the trace completes.</p>
<p>It is recommended that defering the trace transfer be set to true when
using streaming mode and the fuchsia.tracing.controller client is across
the host-device boundary, such as with ffx. In this, or other cases
where sending the trace data could cause exess cpu overhead, the disk
writing cost is preferrable to the cost of sending to the client.</p>
<p>NOTE: defer_transfer only has effect during BufferingMode.STREAMING as
other modes don't otherwise send trace data to the client during a
trace.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>
</td>
        </tr>
</table>

### TraceOptions  {#TraceOptions data-text="TraceOptions"}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=75)*
<p>Covers how a trace will be run when invoking <code>StartRecording</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TraceOptions.duration_ns">
<td><h3 id="TraceOptions.duration_ns" class="add-link hide-from-toc">1</h3></td>
            <td><code>duration_ns</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Determines how long a trace recording will run before terminating in
nanoseconds. This is an &quot;at-least&quot; duration, with the actual
runtime terminating likely a few dozen milliseconds longer.</p>
<p>If this is not set, a trace will run indefinitely and must be stopped
using <code>StopRecording</code>. Or by cleanly shutting down the daemon via
<code>ffx daemon stop</code> or by using the Deamon proxy itself.</p>
</td>
        </tr>
        <tr id="TraceOptions.triggers">
<td><h3 id="TraceOptions.triggers" class="add-link hide-from-toc">2</h3></td>
            <td><code>triggers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Trigger'>Trigger</a>&gt;</code>
            </td>
            <td><p>The triggers to run against this trace.</p>
</td>
        </tr>
        <tr id="TraceOptions.requested_categories">
<td><h3 id="TraceOptions.requested_categories" class="add-link hide-from-toc">3</h3></td>
            <td><code>requested_categories</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#EnabledCategoryList'>EnabledCategoryList</a></code>
            </td>
            <td><p>The requested categories for the trace. These could include
groups, or nothing. These categories are expanded and the expanded
list is in the TraceConfig. This list is used to support the nice UX of
explicitly checking for events with these categories and warn the
user if the no events were captured for any of these categories.</p>
</td>
        </tr>
        <tr id="TraceOptions.compression">
<td><h3 id="TraceOptions.compression" class="add-link hide-from-toc">4</h3></td>
            <td><code>compression</code></td>
            <td>
                <code><a class='link' href='#CompressionType'>CompressionType</a></code>
            </td>
            <td><p>The compression algorithm to use for the trace data.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### TraceStatus  {#TraceStatus data-text="TraceStatus"}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=111)*
<p>Status of the trace session managed by SessionManager</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TraceStatus.duration">
<td><h3 id="TraceStatus.duration" class="add-link hide-from-toc">3</h3></td>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The total duration of the command in fractional seconds. This will not
be set if the command is supposed to run indefinitely.</p>
</td>
        </tr>
        <tr id="TraceStatus.remaining_runtime">
<td><h3 id="TraceStatus.remaining_runtime" class="add-link hide-from-toc">4</h3></td>
            <td><code>remaining_runtime</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The amount of time remaining before the trace terminates. This will not
be set if the command is supposed to run indefinitely.</p>
</td>
        </tr>
        <tr id="TraceStatus.config">
<td><h3 id="TraceStatus.config" class="add-link hide-from-toc">5</h3></td>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#TraceConfig'>TraceConfig</a></code>
            </td>
            <td><p>The original config sent to the <code>StartRecording</code> command.</p>
</td>
        </tr>
        <tr id="TraceStatus.triggers">
<td><h3 id="TraceStatus.triggers" class="add-link hide-from-toc">6</h3></td>
            <td><code>triggers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Trigger'>Trigger</a>&gt;</code>
            </td>
            <td><p>A list of triggers active for this trace. See [Trigger] for more info.</p>
</td>
        </tr>
        <tr id="TraceStatus.task_id">
<td><h3 id="TraceStatus.task_id" class="add-link hide-from-toc">7</h3></td>
            <td><code>task_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>unique id of this trace session.</p>
</td>
        </tr>
</table>

### Trigger  {#Trigger data-text="Trigger"}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=64)*
<p>A trigger is an action that is done when a certain alert has been raised in the
fuchsia tracing system.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Trigger.alert">
<td><h3 id="Trigger.alert" class="add-link hide-from-toc">1</h3></td>
            <td><code>alert</code></td>
            <td>
                <code>string:14</code>
            </td>
            <td><p>The name of the alert being watched.
See fuchsia.tracing.controller.Controller.WatchAlert for more info.</p>
</td>
        </tr>
        <tr id="Trigger.action">
<td><h3 id="Trigger.action" class="add-link hide-from-toc">2</h3></td>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#Action'>Action</a></code>
            </td>
            <td><p>The action to run when this alert has been witnessed.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Provisioner_GetKnownCategories_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Provisioner_GetKnownCategories_Result data-text="Provisioner_GetKnownCategories_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=186)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Provisioner_GetKnownCategories_Result.response">
<td><h3 id="Provisioner_GetKnownCategories_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provisioner_GetKnownCategories_Response'>Provisioner_GetKnownCategories_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Provisioner_GetKnownCategories_Result.framework_err">
<td><h3 id="Provisioner_GetKnownCategories_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Provisioner_GetProviders_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Provisioner_GetProviders_Result data-text="Provisioner_GetProviders_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=181)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Provisioner_GetProviders_Result.response">
<td><h3 id="Provisioner_GetProviders_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Provisioner_GetProviders_Response'>Provisioner_GetProviders_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Provisioner_GetProviders_Result.framework_err">
<td><h3 id="Provisioner_GetProviders_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SessionManager_AbortTraceSession_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SessionManager_AbortTraceSession_Result data-text="SessionManager_AbortTraceSession_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=235)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SessionManager_AbortTraceSession_Result.response">
<td><h3 id="SessionManager_AbortTraceSession_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SessionManager_AbortTraceSession_Response'>SessionManager_AbortTraceSession_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SessionManager_AbortTraceSession_Result.err">
<td><h3 id="SessionManager_AbortTraceSession_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RecordingError'>RecordingError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SessionManager_AbortTraceSession_Result.framework_err">
<td><h3 id="SessionManager_AbortTraceSession_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SessionManager_EndTraceSession_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SessionManager_EndTraceSession_Result data-text="SessionManager_EndTraceSession_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=226)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SessionManager_EndTraceSession_Result.response">
<td><h3 id="SessionManager_EndTraceSession_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SessionManager_EndTraceSession_Response'>SessionManager_EndTraceSession_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SessionManager_EndTraceSession_Result.err">
<td><h3 id="SessionManager_EndTraceSession_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RecordingError'>RecordingError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SessionManager_EndTraceSession_Result.framework_err">
<td><h3 id="SessionManager_EndTraceSession_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SessionManager_GetKnownCategories_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SessionManager_GetKnownCategories_Result data-text="SessionManager_GetKnownCategories_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=201)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SessionManager_GetKnownCategories_Result.response">
<td><h3 id="SessionManager_GetKnownCategories_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SessionManager_GetKnownCategories_Response'>SessionManager_GetKnownCategories_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SessionManager_GetKnownCategories_Result.framework_err">
<td><h3 id="SessionManager_GetKnownCategories_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SessionManager_GetProviders_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SessionManager_GetProviders_Result data-text="SessionManager_GetProviders_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=196)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SessionManager_GetProviders_Result.response">
<td><h3 id="SessionManager_GetProviders_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SessionManager_GetProviders_Response'>SessionManager_GetProviders_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SessionManager_GetProviders_Result.framework_err">
<td><h3 id="SessionManager_GetProviders_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SessionManager_StartTraceSessionOnBoot_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SessionManager_StartTraceSessionOnBoot_Result data-text="SessionManager_StartTraceSessionOnBoot_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=217)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SessionManager_StartTraceSessionOnBoot_Result.response">
<td><h3 id="SessionManager_StartTraceSessionOnBoot_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SessionManager_StartTraceSessionOnBoot_Response'>SessionManager_StartTraceSessionOnBoot_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SessionManager_StartTraceSessionOnBoot_Result.err">
<td><h3 id="SessionManager_StartTraceSessionOnBoot_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RecordingError'>RecordingError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SessionManager_StartTraceSessionOnBoot_Result.framework_err">
<td><h3 id="SessionManager_StartTraceSessionOnBoot_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SessionManager_StartTraceSession_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SessionManager_StartTraceSession_Result data-text="SessionManager_StartTraceSession_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=209)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SessionManager_StartTraceSession_Result.response">
<td><h3 id="SessionManager_StartTraceSession_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SessionManager_StartTraceSession_Response'>SessionManager_StartTraceSession_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SessionManager_StartTraceSession_Result.err">
<td><h3 id="SessionManager_StartTraceSession_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RecordingError'>RecordingError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SessionManager_StartTraceSession_Result.framework_err">
<td><h3 id="SessionManager_StartTraceSession_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SessionManager_Status_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SessionManager_Status_Result data-text="SessionManager_Status_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=238)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SessionManager_Status_Result.response">
<td><h3 id="SessionManager_Status_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TraceStatus'>TraceStatus</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SessionManager_Status_Result.err">
<td><h3 id="SessionManager_Status_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RecordingError'>RecordingError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SessionManager_Status_Result.framework_err">
<td><h3 id="SessionManager_Status_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Session_FlushBuffers_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Session_FlushBuffers_Result data-text="Session_FlushBuffers_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=304)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Session_FlushBuffers_Result.response">
<td><h3 id="Session_FlushBuffers_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Session_FlushBuffers_Response'>Session_FlushBuffers_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Session_FlushBuffers_Result.err">
<td><h3 id="Session_FlushBuffers_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FlushError'>FlushError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Session_FlushBuffers_Result.framework_err">
<td><h3 id="Session_FlushBuffers_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Session_StartTracing_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Session_StartTracing_Result data-text="Session_StartTracing_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=268)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Session_StartTracing_Result.response">
<td><h3 id="Session_StartTracing_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Session_StartTracing_Response'>Session_StartTracing_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Session_StartTracing_Result.err">
<td><h3 id="Session_StartTracing_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#StartError'>StartError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Session_StartTracing_Result.framework_err">
<td><h3 id="Session_StartTracing_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Session_StopTracing_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Session_StopTracing_Result data-text="Session_StopTracing_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=275)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Session_StopTracing_Result.response">
<td><h3 id="Session_StopTracing_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StopResult'>StopResult</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Session_StopTracing_Result.err">
<td><h3 id="Session_StopTracing_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#StopError'>StopError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Session_StopTracing_Result.framework_err">
<td><h3 id="Session_StopTracing_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Session_WatchAlert_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Session_WatchAlert_Result data-text="Session_WatchAlert_Result"}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=285)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Session_WatchAlert_Result.response">
<td><h3 id="Session_WatchAlert_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Session_WatchAlert_Response'>Session_WatchAlert_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Session_WatchAlert_Result.framework_err">
<td><h3 id="Session_WatchAlert_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="MAX_ALERT_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=14">MAX_ALERT_NAME_LENGTH</a></td>
                <td>
                    <code>14</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of an alert name.</p>
</td>
        </tr>
        <tr id="MAX_NUM_PROVIDERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=11">MAX_NUM_PROVIDERS</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of providers supported.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AlertName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl;l=17">AlertName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_ALERT_NAME_LENGTH'>MAX_ALERT_NAME_LENGTH</a></code>]</td>
            <td><p>aliases</p>
</td>
        </tr>
</table>
