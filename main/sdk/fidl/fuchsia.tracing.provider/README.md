<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.tracing.provider

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Provider {#Provider}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=15)*
<p>The provider interface which applications must implement and register
with the <code>TraceRegistry</code> to participate in tracing.</p>
<p>See //zircon/system/ulib/trace-provider/ for a C++ implementation of
this interface which can easily be configured by an application.</p>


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


## Registry {#Registry}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=67)*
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


## **STRUCTS**

### ProviderConfig [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProviderConfig data-text="ProviderConfig"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=106)*
<p>Trace provider configuration.</p>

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

### StartOptions  {#StartOptions data-text="StartOptions"}
*Defined in [fuchsia.tracing.provider/provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.provider/provider.fidl;l=127)*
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






