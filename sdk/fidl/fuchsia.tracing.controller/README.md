[TOC]

# fuchsia.tracing.controller


## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#58)*

<p>The controller interface used by the trace tool to initialize/start/stop/terminate tracing.</p>
<p>The trace controller may lightly validate the structure of
trace records as it copies them from trace buffers into the output.
In particular, it may verify the size of each record header to ensure
that the framing of trace records in the data stream is maintained.</p>
<p>The trace controller does not validate the contents of the trace records
themselves.  For example, it does not try to check argument lengths in
events.  This ensures that the trace format can be extended without needing
to modify the trace controller.</p>

### InitializeTracing {#InitializeTracing}

<p>Requests to initialize tracing with the specified |config|.</p>
<p>A bad request will terminate the connection.</p>
<p>The trace controller emits trace data to <code>output</code> as a sequence of
binary formatted trace records.  Traces obtained from different providers
are delimited by metadata records within the stream.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#TraceConfig'>TraceConfig</a></code>
            </td>
        </tr><tr>
            <td><code>output</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>



### TerminateTracing {#TerminateTracing}

<p>Requests to terminate tracing.</p>
<p>If tracing has not yet stopped it is stopped first.
If |options.write_results| is true, then the trace controller
continues to transfer any remaining data to the output socket
until finished, then closes the output.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#TerminateOptions'>TerminateOptions</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TerminateResult'>TerminateResult</a></code>
            </td>
        </tr></table>

### StartTracing {#StartTracing}

<p>Requests to start tracing with the specified |options|.</p>
<p>If tracing has already started then the request is ignored,
except to send back an error code.</p>
<p>The trace controller acknowledges the request when all
registered providers have been started or after
|TraceConfig.start_timeout_milliseconds| milliseconds.
One useful reason for the has-started acknowledgement is that the
trace program can start a program to trace knowing that all the
providers are started.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#StartOptions'>StartOptions</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_StartTracing_Result'>Controller_StartTracing_Result</a></code>
            </td>
        </tr></table>

### StopTracing {#StopTracing}

<p>Requests to stop tracing.</p>
<p>If tracing has already stopped then this does nothing.
Returning a result lets callers know when it's ok to, for example,
start tracing again.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#StopOptions'>StopOptions</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### GetProviders {#GetProviders}

<p>Return the set of registered providers.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>providers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProviderInfo'>ProviderInfo</a>&gt;[100]</code>
            </td>
        </tr></table>

### GetKnownCategories {#GetKnownCategories}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>categories</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#KnownCategory'>KnownCategory</a>&gt;[100]</code>
            </td>
        </tr></table>

### OnSessionStateChange {#OnSessionStateChange}

<p>Event sent when the session state changes.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#SessionState'>SessionState</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### SomeLongAnonymousPrefix0 {#SomeLongAnonymousPrefix0}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#66)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#TraceConfig'>TraceConfig</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>output</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix1 {#SomeLongAnonymousPrefix1}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#74)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#TerminateOptions'>TerminateOptions</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix2 {#SomeLongAnonymousPrefix2}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#74)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TerminateResult'>TerminateResult</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix3 {#SomeLongAnonymousPrefix3}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#87)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#StartOptions'>StartOptions</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Controller_StartTracing_Response {#Controller_StartTracing_Response}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#87)*





<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### SomeLongAnonymousPrefix4 {#SomeLongAnonymousPrefix4}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#87)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_StartTracing_Result'>Controller_StartTracing_Result</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix5 {#SomeLongAnonymousPrefix5}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#94)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#StopOptions'>StopOptions</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix8 {#SomeLongAnonymousPrefix8}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#97)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>providers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProviderInfo'>ProviderInfo</a>&gt;[100]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix10 {#SomeLongAnonymousPrefix10}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#100)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>categories</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#KnownCategory'>KnownCategory</a>&gt;[100]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix11 {#SomeLongAnonymousPrefix11}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#103)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#SessionState'>SessionState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### KnownCategory {#KnownCategory}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#225)*



<p>Result of |GetKnownCategories|.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>description</code></td>
            <td>
                <code>string[400]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### SessionState {#SessionState}
Type: <code>uint32</code>

*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#26)*

<p>The state of the tracing session.
A &quot;session&quot; is everything between |Initialize| and |Terminate|.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>READY</code></td>
            <td><code>1</code></td>
            <td><p>The tracing system is ready for a new session.
There can be only one session at a time.</p>
</td>
        </tr><tr>
            <td><code>INITIALIZED</code></td>
            <td><code>2</code></td>
            <td><p>A new tracing session has been initialized.</p>
</td>
        </tr><tr>
            <td><code>STARTING</code></td>
            <td><code>3</code></td>
            <td><p>Tracing is in the midst of starting.</p>
</td>
        </tr><tr>
            <td><code>STARTED</code></td>
            <td><code>4</code></td>
            <td><p>Tracing has started.</p>
</td>
        </tr><tr>
            <td><code>STOPPING</code></td>
            <td><code>5</code></td>
            <td><p>Tracing is in the midst of being stopped.</p>
</td>
        </tr><tr>
            <td><code>STOPPED</code></td>
            <td><code>6</code></td>
            <td><p>Tracing has fully stopped.</p>
</td>
        </tr><tr>
            <td><code>TERMINATING</code></td>
            <td><code>7</code></td>
            <td><p>Tracing is in the midst of being terminated.
Once the system has completely terminated the session it goes back
to the READY state.</p>
</td>
        </tr></table>

### BufferingMode {#BufferingMode}
Type: <code>uint8</code>

*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#107)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>ONESHOT</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>CIRCULAR</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>STREAMING</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### BufferDisposition {#BufferDisposition}
Type: <code>uint8</code>

*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#160)*

<p>Choices for clearing/retaining trace buffer contents at Start.
A brief summary of buffer contents:
The trace buffer is divided into two main pieces: durable and
non-durable.
The durable portion contains things like the string and thread data for
their respective references (trace_encoded_string_ref_t and
trace_encoded_thread_ref_t). The non-durable portion contains the rest of
the trace data like events); this is the portion that, for example, is
discarded in circular buffering mode when the (non-durable) buffer fills.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>CLEAR_ALL</code></td>
            <td><code>1</code></td>
            <td><p>Clear the entire buffer, including durable buffer contents.
N.B. If this is done mid-session, then string and thread references
from prior to this point will become invalid - the underlying data
will be gone. To prevent this save buffer contents before clearing.</p>
<p>This is typically used when buffer contents were saved after the
preceding Stop.</p>
</td>
        </tr><tr>
            <td><code>CLEAR_NONDURABLE</code></td>
            <td><code>2</code></td>
            <td><p>Clear the non-durable portion of the buffer, retaining the durable
portion.</p>
<p>This is typically used when buffer contents were not saved after the
preceding Stop and the current contents are to be discarded.</p>
</td>
        </tr><tr>
            <td><code>RETAIN</code></td>
            <td><code>3</code></td>
            <td><p>Retain buffer contents. New trace data is added whether the previous
trace run left off.</p>
<p>This is typically used when buffer contents were not saved after the
preceding Stop and the current contents are to be retained.</p>
</td>
        </tr></table>

### StartErrorCode {#StartErrorCode}
Type: <code>uint32</code>

*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#186)*

<p>Error codes from Start operations.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>NOT_INITIALIZED</code></td>
            <td><code>1</code></td>
            <td><p>Tracing hasn't been initialized, not ready to start.</p>
</td>
        </tr><tr>
            <td><code>ALREADY_STARTED</code></td>
            <td><code>2</code></td>
            <td><p>Tracing has already been started.</p>
</td>
        </tr><tr>
            <td><code>STOPPING</code></td>
            <td><code>3</code></td>
            <td><p>Tracing is currently being stopped.</p>
</td>
        </tr><tr>
            <td><code>TERMINATING</code></td>
            <td><code>4</code></td>
            <td><p>Tracing is currently being terminated.</p>
</td>
        </tr></table>



## **TABLES**

### ProviderSpec {#ProviderSpec}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#114)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>buffer_size_megabytes_hint</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### TraceConfig {#TraceConfig}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#120)*

<p>Provides options for the trace.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>categories</code></td>
            <td>
                <code>vector&lt;string&gt;[100]</code>
            </td>
            <td><p>The trace categories to record, or an empty array for all.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>buffer_size_megabytes_hint</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Suggested size of trace buffer which each provider should receive.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>start_timeout_milliseconds</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Acknowledge start request after at most <code>start_timeout_milliseconds</code>.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>buffering_mode</code></td>
            <td>
                <code><a class='link' href='#BufferingMode'>BufferingMode</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>5</td>
            <td><code>provider_specs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProviderSpec'>ProviderSpec</a>&gt;[100]</code>
            </td>
            <td><p>Overrides for particular providers.</p>
</td>
        </tr></table>

### TerminateOptions {#TerminateOptions}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#140)*

<p>Terminate options.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>write_results</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true then write trace results.
If false then discard trace results.</p>
</td>
        </tr></table>

### TerminateResult {#TerminateResult}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#147)*

<p>Result of a terminate request.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### StartOptions {#StartOptions}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#198)*

<p>Additional options to control trace data collection.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>buffer_disposition</code></td>
            <td>
                <code><a class='link' href='#BufferDisposition'>BufferDisposition</a></code>
            </td>
            <td><p>Whether and how to clear the buffer when starting data collection.
This allows, for example, multiple Start/Stop trace runs to be
collected in the same buffer.</p>
<p>If the preceding |Stop()| request had |save_after_stopped=true|
then this value is overridden to CLEAR_ENTIRE_BUFFER to avoid
duplicate data being saved.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>additional_categories</code></td>
            <td>
                <code>vector&lt;string&gt;[100]</code>
            </td>
            <td><p>The trace categories to add to the initial set provided in
|TraceConfig|. If the combined number of categories goes over the
limit then the extra categories past the limit are discarded.</p>
</td>
        </tr></table>

### StopOptions {#StopOptions}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#216)*

<p>Additional options to control stopping of a trace.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>write_results</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true then write all collected data after tracing has stopped.
This is useful in situations where one wants to clear the buffer
before starting the next trace, without having to first terminate the
trace and start a new one.</p>
</td>
        </tr></table>

### ProviderInfo {#ProviderInfo}


*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#233)*

<p>Result of |GetProviders|.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The provider's ID, assigned by trace-manager.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>pid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td><p>The provider's pid.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td><p>The name of the provider.</p>
</td>
        </tr></table>



## **UNIONS**

### Controller_StartTracing_Result {#Controller_StartTracing_Result}
*Defined in [fuchsia.tracing.controller/trace_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#87)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_StartTracing_Response'>Controller_StartTracing_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#StartErrorCode'>StartErrorCode</a></code>
            </td>
            <td></td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NUM_PROVIDERS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#10">MAX_NUM_PROVIDERS</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of providers supported.</p>
</td>
        </tr>
    <tr id="MAX_PROVIDER_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#13">MAX_PROVIDER_NAME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of a provider's name.</p>
</td>
        </tr>
    <tr id="MAX_NUM_CATEGORIES">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#16">MAX_NUM_CATEGORIES</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of categories supported.</p>
</td>
        </tr>
    <tr id="MAX_CATEGORY_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#19">MAX_CATEGORY_NAME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of a category name.</p>
</td>
        </tr>
    <tr id="MAX_CATEGORY_DESCRIPTION_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.tracing.controller/trace_controller.fidl#22">MAX_CATEGORY_DESCRIPTION_LENGTH</a></td>
            <td>
                    <code>400</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of a category description.</p>
</td>
        </tr>
    
</table>



