<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.tracing.provider

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Provider {#Provider}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=16)*
<p>The provider interface which applications must implement and register
with the <code>TraceRegistry</code> to participate in tracing.</p>
<p>See //zircon/system/ulib/trace-provider/ for a C++ implementation of
this interface which can easily be configured by an application.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span></div>


### GetKnownCategories {#Provider.GetKnownCategories}

<p>Gets the trace categories that might be produced by this provider.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#Provider.GetKnownCategories_Request}

&lt;EMPTY&gt;


#### Response {#Provider.GetKnownCategories_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>categories</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#KnownCategory'>KnownCategory</a>&gt;:5000</code>
            </td>
        </tr>
</table>

### Initialize {#Provider.Initialize}

<p>Initialize tracing and prepare for writing trace records for events in
the specified <code>categories</code> into <code>buffer</code> using <code>fifo</code> for signaling.
Tracing hasn't started yet, a <code>Start()</code> call is still required.</p>
<p>At most one trace can be active at a time. Subsequent <code>Initialize()</code>
requests received prior to a <code>Terminate()</code> call must be ignored.</p>



#### Request {#Provider.Initialize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#ProviderConfig'>ProviderConfig</a></code>
            </td>
        </tr>
</table>


### Start {#Provider.Start}

<p>Begin tracing.</p>
<p>If tracing has already started the provider must ignore the request.</p>
<p>There is no result. The provider must send a <code>TRACE_PROVIDER_STARTED</code>
packet on <code>fifo</code> to indicate success/failure of starting.</p>



#### Request {#Provider.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#StartOptions'>StartOptions</a></code>
            </td>
        </tr>
</table>


### Stop {#Provider.Stop}

<p>Stop tracing.</p>
<p>If tracing has already stopped the provider must ignore the request.</p>
<p>Once the provider has finished writing any final events to the trace
buffer, it must send a <code>TRACE_PROVIDER_STOPPED</code> packet on <code>fifo</code>.
Note that multiple <code>Start,Stop</code> requests can be received between
<code>Initialize,Terminate</code>.</p>



#### Request {#Provider.Stop_Request}

&lt;EMPTY&gt;


### Terminate {#Provider.Terminate}

<p>Terminate tracing.</p>
<p>Tracing is stopped first if not already stopped.
After tracing has fully terminated the provider must close both
<code>buffer</code> and <code>fifo</code> to indicate to the trace manager that tracing is
finished.</p>



#### Request {#Provider.Terminate_Request}

&lt;EMPTY&gt;


## ProviderV2 {#ProviderV2}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=70)*
<p>The provider interface which applications must implement and register
with the <code>TraceRegistry</code> to participate in tracing.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Flush {#ProviderV2.Flush}

<p>Requests the provider its buffer to be read out, regardless of it is
full or not.</p>
<p>Normally streaming mode only sends data once it has enough data to
require a buffer swap and data flush. This produces fewer, but larger
and bursty data transfers.</p>
<p>Some clients may want more regular smaller data transfers. These clients
may instead manually invoke Flush whenever they are ready for
data.</p>



#### Request {#ProviderV2.Flush_Request}

&lt;EMPTY&gt;


### GetKnownCategories {#ProviderV2.GetKnownCategories}

<p>Gets the trace categories that might be produced by this provider.</p>



#### Request {#ProviderV2.GetKnownCategories_Request}

&lt;EMPTY&gt;


#### Response {#ProviderV2.GetKnownCategories_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProviderV2_GetKnownCategories_Result'>ProviderV2_GetKnownCategories_Result</a></code>
            </td>
        </tr>
</table>

### Initialize {#ProviderV2.Initialize}

<p>Initialize tracing and prepare for writing trace records for events in
the specified <code>categories</code> into <code>buffer</code>.
Tracing hasn't started yet, a <code>Start()</code> call is still required.</p>
<p>At most one trace can be active at a time. Subsequent <code>Initialize()</code>
requests received prior to a <code>Terminate()</code> call must be ignored.</p>



#### Request {#ProviderV2.Initialize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#ProviderConfigV2'>ProviderConfigV2</a></code>
            </td>
        </tr>
</table>


### NotifyBufferSaved {#ProviderV2.NotifyBufferSaved}

<p>A buffer has been saved (streaming mode only).</p>



#### Request {#ProviderV2.NotifyBufferSaved_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>wrapped_count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>durable_data_end</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


### OnAlert {#ProviderV2.OnAlert}

<p>Sends an alert.</p>




#### Response {#ProviderV2.OnAlert_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:14</code>
            </td>
        </tr>
</table>

### OnSaveBuffer {#ProviderV2.OnSaveBuffer}

<p>A buffer is full and needs to be saved (streaming mode only).</p>




#### Response {#ProviderV2.OnSaveBuffer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>wrapped_count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>durable_data_end</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>

### Start {#ProviderV2.Start}

<p>Begin tracing.</p>
<p>If tracing has already started the provider must ignore the request.</p>



#### Request {#ProviderV2.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#StartOptions'>StartOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#ProviderV2.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProviderV2_Start_Result'>ProviderV2_Start_Result</a></code>
            </td>
        </tr>
</table>

### Stop {#ProviderV2.Stop}

<p>Stop tracing.</p>
<p>If tracing has already stopped the provider must ignore the request.</p>
<p>Once the provider has finished writing any final events to the trace
buffer, it must send an <code>OnStopped()</code> event.
Note that multiple <code>Start,Stop</code> requests can be received between
<code>Initialize,Terminate</code>.</p>



#### Request {#ProviderV2.Stop_Request}

&lt;EMPTY&gt;


#### Response {#ProviderV2.Stop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProviderV2_Stop_Result'>ProviderV2_Stop_Result</a></code>
            </td>
        </tr>
</table>

### Terminate {#ProviderV2.Terminate}

<p>Terminate tracing.</p>
<p>Tracing is stopped first if not already stopped.</p>



#### Request {#ProviderV2.Terminate_Request}

&lt;EMPTY&gt;


#### Response {#ProviderV2.Terminate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProviderV2_Terminate_Result'>ProviderV2_Terminate_Result</a></code>
            </td>
        </tr>
</table>

## Registry {#Registry}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=150)*
<p>The service which trace providers use to register themselves with
the tracing system.
Note that one property of this interface is that once registration is made
the provider can drop this connection.</p>


### RegisterProvider {#Registry.RegisterProvider}

<p>Registers the trace provider.
Note: Registration is asynchronous, it's only at some point after this
returns that the provider is actually registered.
To unregister, simply close the Provider pipe.
<code>pid</code> is the process id of the provider, <code>name</code> is the name of the
provider. Both of these are used in logging and diagnostic messages.</p>
<h1>Deprecation</h1>
<p>Use &quot;RegisterV2&quot; instead to use the FIDL-based coordination protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span></div>



#### Request {#Registry.RegisterProvider_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>provider</code></td>
            <td>
                <code>client_end:<a class='link' href='#Provider'>Provider</a></code>
            </td>
        </tr>
        <tr>
            <td><code>pid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
        </tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:100</code>
            </td>
        </tr>
</table>


### RegisterProviderSynchronously {#Registry.RegisterProviderSynchronously}

<p>Registers the trace provider synchronously. The call doesn't return
until the provider is registered.
On return <code>s</code> is <code>ZX_OK</code> if registration was successful.
<code>started</code> is true if tracing has already started, which is a hint to
the provider to wait for the Start() message before continuing if it
wishes to not drop trace records before Start() is received.
To unregister, simply close the Provider pipe.
<code>pid</code> is the process id of the provider, <code>name</code> is the name of the
provider. Both of these are used in logging and diagnostic messages.</p>
<h1>Deprecation</h1>
<p>Use &quot;RegisterV2Synchronously&quot; instead to use the FIDL-based coordination protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span></div>



#### Request {#Registry.RegisterProviderSynchronously_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>provider</code></td>
            <td>
                <code>client_end:<a class='link' href='#Provider'>Provider</a></code>
            </td>
        </tr>
        <tr>
            <td><code>pid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
        </tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:100</code>
            </td>
        </tr>
</table>


#### Response {#Registry.RegisterProviderSynchronously_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>started</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>

### RegisterV2 {#Registry.RegisterV2}

<p>Registers the trace provider using the V2 protocol.</p>
<p>Note: Registration is asynchronous, it's only at some point after this
returns that the provider is actually registered.</p>
<p>To unregister, close the <code>provider</code> connection.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Registry.RegisterV2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>provider</code></td>
            <td>
                <code>client_end:<a class='link' href='#ProviderV2'>ProviderV2</a></code>
            </td>
        </tr>
        <tr>
            <td><code>pid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
        </tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:100</code>
            </td>
        </tr>
</table>


### RegisterV2Synchronously {#Registry.RegisterV2Synchronously}

<p>Registers the trace provider synchronously using the V2 protocol.</p>
<p>The call doesn't return until the provider is registered. Most callers
should use RegisterV2 unless they need to synchronize with they tracing
system to ensure that specific events are captured.</p>
<p>To unregister, close the <code>provider</code> connection.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Registry.RegisterV2Synchronously_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>provider</code></td>
            <td>
                <code>client_end:<a class='link' href='#ProviderV2'>ProviderV2</a></code>
            </td>
        </tr>
        <tr>
            <td><code>pid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
        </tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:100</code>
            </td>
        </tr>
</table>


#### Response {#Registry.RegisterV2Synchronously_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Registry_RegisterV2Synchronously_Result'>Registry_RegisterV2Synchronously_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### ProviderConfig [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProviderConfig data-text="ProviderConfig"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=236)*
<p>Trace provider configuration.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ProviderConfig.buffering_mode">
            <td><code>buffering_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#BufferingMode'>BufferingMode</a></code>
            </td>
            <td><p><code>buffering_mode</code> specifies what happens when the buffer fills.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>
</td>
            <td>No default</td>
        </tr>
        <tr id="ProviderConfig.buffer">
            <td><code>buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>The buffer to write trace records into.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ProviderConfig.fifo">
            <td><code>fifo</code></td>
            <td>
                <code>handle&lt;fifo&gt;</code>
            </td>
            <td><p>When the trace provider observes <code>ZX_FIFO_PEER_CLOSED</code> on <code>fifo</code>, it
must assume the trace manager has terminated abnormally (since <code>Stop</code>
was not received as usual) and stop tracing automatically, discarding
any in-flight trace data.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ProviderConfig.categories">
            <td><code>categories</code></td>
            <td>
                <code>vector&lt;string:100&gt;:5000</code>
            </td>
            <td><p>What trace categories to collect data for.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>
</td>
            <td>No default</td>
        </tr>
</table>

### ProviderV2_GetKnownCategories_Response  {#ProviderV2_GetKnownCategories_Response data-text="ProviderV2_GetKnownCategories_Response"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=105)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ProviderV2_GetKnownCategories_Response.categories">
            <td><code>categories</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#KnownCategory'>KnownCategory</a>&gt;:5000</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ProviderV2_Start_Response  {#ProviderV2_Start_Response data-text="ProviderV2_Start_Response"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=87)*

&lt;EMPTY&gt;

### ProviderV2_Stop_Response  {#ProviderV2_Stop_Response data-text="ProviderV2_Stop_Response"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=97)*

&lt;EMPTY&gt;

### ProviderV2_Terminate_Response  {#ProviderV2_Terminate_Response data-text="ProviderV2_Terminate_Response"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=102)*

&lt;EMPTY&gt;

### Registry_RegisterV2Synchronously_Response  {#Registry_RegisterV2Synchronously_Response data-text="Registry_RegisterV2Synchronously_Response"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=222)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Registry_RegisterV2Synchronously_Response.started">
            <td><code>started</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>true if tracing has already started, which is a hint to the provider
to wait for the Start() message before continuing if it wishes to
not drop trace records before Start() is received.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### StartOptions  {#StartOptions data-text="StartOptions"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=271)*
<p>Additional options to control tracing at start.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="StartOptions.buffer_disposition">
            <td><code>buffer_disposition</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#BufferDisposition'>BufferDisposition</a></code>
            </td>
            <td><p>Whether and how to clear the buffer when starting data collection.
This allows, for example, multiple Start/Stop trace runs to be
collected in the same buffer.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>
</td>
            <td>No default</td>
        </tr>
        <tr id="StartOptions.additional_categories">
            <td><code>additional_categories</code></td>
            <td>
                <code>vector&lt;string:100&gt;:5000</code>
            </td>
            <td><p>The trace categories to add to the initial set provided in
<code>ProviderConfig</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>
</td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### ProviderConfigV2 [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProviderConfigV2 data-text="ProviderConfigV2"}


*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=258)*
<p>Trace provider configuration.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProviderConfigV2.buffering_mode">
<td><h3 id="ProviderConfigV2.buffering_mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffering_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing/'>fuchsia.tracing</a>/<a class='link' href='../fuchsia.tracing/#BufferingMode'>BufferingMode</a></code>
            </td>
            <td><p><code>buffering_mode</code> specifies what happens when the buffer fills.</p>
</td>
        </tr>
        <tr id="ProviderConfigV2.buffer">
<td><h3 id="ProviderConfigV2.buffer" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>The buffer to write trace records into.</p>
</td>
        </tr>
        <tr id="ProviderConfigV2.categories">
<td><h3 id="ProviderConfigV2.categories" class="add-link hide-from-toc">3</h3></td>
            <td><code>categories</code></td>
            <td>
                <code>vector&lt;string:100&gt;:5000</code>
            </td>
            <td><p>What trace categories to collect data for.</p>
</td>
        </tr>
</table>


## **UNIONS**

### ProviderV2_GetKnownCategories_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProviderV2_GetKnownCategories_Result data-text="ProviderV2_GetKnownCategories_Result"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=105)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProviderV2_GetKnownCategories_Result.response">
<td><h3 id="ProviderV2_GetKnownCategories_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProviderV2_GetKnownCategories_Response'>ProviderV2_GetKnownCategories_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProviderV2_GetKnownCategories_Result.framework_err">
<td><h3 id="ProviderV2_GetKnownCategories_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ProviderV2_Start_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProviderV2_Start_Result data-text="ProviderV2_Start_Result"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=87)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProviderV2_Start_Result.response">
<td><h3 id="ProviderV2_Start_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProviderV2_Start_Response'>ProviderV2_Start_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProviderV2_Start_Result.framework_err">
<td><h3 id="ProviderV2_Start_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ProviderV2_Stop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProviderV2_Stop_Result data-text="ProviderV2_Stop_Result"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=97)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProviderV2_Stop_Result.response">
<td><h3 id="ProviderV2_Stop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProviderV2_Stop_Response'>ProviderV2_Stop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProviderV2_Stop_Result.framework_err">
<td><h3 id="ProviderV2_Stop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ProviderV2_Terminate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProviderV2_Terminate_Result data-text="ProviderV2_Terminate_Result"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=102)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProviderV2_Terminate_Result.response">
<td><h3 id="ProviderV2_Terminate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProviderV2_Terminate_Response'>ProviderV2_Terminate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProviderV2_Terminate_Result.framework_err">
<td><h3 id="ProviderV2_Terminate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Registry_RegisterV2Synchronously_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Registry_RegisterV2Synchronously_Result data-text="Registry_RegisterV2Synchronously_Result"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=222)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Registry_RegisterV2Synchronously_Result.response">
<td><h3 id="Registry_RegisterV2Synchronously_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Registry_RegisterV2Synchronously_Response'>Registry_RegisterV2Synchronously_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Registry_RegisterV2Synchronously_Result.err">
<td><h3 id="Registry_RegisterV2Synchronously_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Registry_RegisterV2Synchronously_Result.framework_err">
<td><h3 id="Registry_RegisterV2Synchronously_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=65">MAX_ALERT_NAME_LENGTH</a></td>
                <td>
                    <code>14</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of an alert name.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
