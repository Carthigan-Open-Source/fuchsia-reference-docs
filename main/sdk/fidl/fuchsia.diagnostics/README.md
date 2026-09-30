<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.diagnostics

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## ArchiveAccessor {#ArchiveAccessor}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=167)*
<p>Outer protocol for interacting with the different diagnostics data sources.</p>


### StreamDiagnostics {#ArchiveAccessor.StreamDiagnostics}

<p>Creates an iterator over diagnostics data on the system.</p>
<ul>
<li>The iterator may be finite by streaming in SNAPSHOT mode, serving only the
current state of diagnostics data on the system.</li>
<li>The iterator may be infinite by streaming in either SNAPSHOT_THEN_SUBSCRIBE
or SUBSCRIBE mode; the prior first provides iteration over the current state of
the sytem, and then both provide ongoing iteration over newly arriving diagnostics
data.</li>
</ul>
<ul>
<li>
<p>request <code>result stream</code> a [fuchsia.diagnostics/BatchIterator] that diagnostic
records are exposed to the client over.</p>
<ul>
<li>epitaphs:
<ul>
<li>INVALID_ARGS: A required argument in the StreamParameters struct was missing.</li>
<li>WRONG_TYPE: A selector provided by the StreamParameters struct was incorrectly
formatted.</li>
</ul>
</li>
</ul>
</li>
<li>
<p>request <code>stream_parameters</code> is a [fuchsia.diagnostics/StreamParameter] which
specifies how to configure the stream.</p>
</li>
</ul>



#### Request {#ArchiveAccessor.StreamDiagnostics_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>stream_parameters</code></td>
            <td>
                <code><a class='link' href='#StreamParameters'>StreamParameters</a></code>
            </td>
        </tr>
        <tr>
            <td><code>result_stream</code></td>
            <td>
                <code>server_end:<a class='link' href='#BatchIterator'>BatchIterator</a></code>
            </td>
        </tr>
</table>


### StreamDiagnosticsToSocket {#ArchiveAccessor.StreamDiagnosticsToSocket}

<p>Stream diagnostics data directly to a socket.
This is intended for host tools or components that prefer socket-based streaming.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#ArchiveAccessor.StreamDiagnosticsToSocket_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>stream_parameters</code></td>
            <td>
                <code><a class='link' href='#StreamParameters'>StreamParameters</a></code>
            </td>
        </tr>
        <tr>
            <td><code>stream</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
</table>


#### Response {#ArchiveAccessor.StreamDiagnosticsToSocket_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ArchiveAccessor_StreamDiagnosticsToSocket_Result'>ArchiveAccessor_StreamDiagnosticsToSocket_Result</a></code>
            </td>
        </tr>
</table>

### WaitForReady {#ArchiveAccessor.WaitForReady}

<p>Ensures that the connection with the server was established to prevent
races when using other pipelined methods of this protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#ArchiveAccessor.WaitForReady_Request}

&lt;EMPTY&gt;


#### Response {#ArchiveAccessor.WaitForReady_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ArchiveAccessor_WaitForReady_Result'>ArchiveAccessor_WaitForReady_Result</a></code>
            </td>
        </tr>
</table>

## BatchIterator {#BatchIterator}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=206)*
<p>Conceptually, a directory iterator, where each element in the iterator is a single
complete file that can be concatenated with other results.</p>


### GetNext {#BatchIterator.GetNext}

<p>Returns a vector of [fuchsia.diagnostics/FormattedContent] structs
with a format dictated by the format_settings argument provided to the Reader protocol
which spawned this BatchIterator.</p>
<p>An empty vector implies that the data hierarchy has been fully iterated, and subsequent
GetNext calls will always return the empty vector.</p>
<p>When the BatchIterator is serving results via subscription model, calls to GetNext will
hang until there is new data available, it will not return an empty vector.</p>
<ul>
<li>returns a vector of FormattedContent structs. Clients connected to a
Batch are expected to call GetNext() until an empty vector
is returned, denoting that the entire data hierarchy has been read.</li>
</ul>
<ul>
<li>error a [fuchsia.diagnostics/ReaderError]
value indicating that there was an issue reading the underlying data hierarchies
or formatting those hierarchies to populate the <code>batch</code>. Note, these
issues do not include a single component's data hierarchy failing to be read.
The iterator is tolerant of individual component data sources failing to be read,
whether that failure is a timeout or a malformed binary file.
In the event that a GetNext call fails, that subset of the data hierarchy results is
dropped, but future calls to GetNext will provide new subsets of
FormattedDataHierarchies.</li>
</ul>



#### Request {#BatchIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#BatchIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BatchIterator_GetNext_Result'>BatchIterator_GetNext_Result</a></code>
            </td>
        </tr>
</table>

### WaitForReady {#BatchIterator.WaitForReady}

<p>Indicates that the BatchIterator has been connected. If the
BatchIterator hasn't been connected, this method will hang until it is.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>



#### Request {#BatchIterator.WaitForReady_Request}

&lt;EMPTY&gt;


#### Response {#BatchIterator.WaitForReady_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BatchIterator_WaitForReady_Result'>BatchIterator_WaitForReady_Result</a></code>
            </td>
        </tr>
</table>

## LogFlusher {#LogFlusher}
*Defined in [fuchsia.diagnostics/log_flush.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/log_flush.fidl;l=9)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### WaitUntilFlushed {#LogFlusher.WaitUntilFlushed}

<p>Flushes all pending logs through the logging pipeline
to the serial port. Logs written to sockets prior to
the call to Flush are guaranteed to be fully written
to serial when this returns. Logs written to sockets
after this call has been received by Archivist are
not guaranteed to be flushed.
Additionally, sockets must actually be connected to the Archivist
before this call is made. If a socket hasn't been
received by Archivist yet, those logs may be dropped.
To ensure that logs are properly flushed, make sure
to wait for the initial interest when logging.
Important note: This may be called from the host,
but host sockets will NOT be flushed by this method.
If you write data from the host (not on the device,
there is no guarantee that such logs will ever be printed).</p>



#### Request {#LogFlusher.WaitUntilFlushed_Request}

&lt;EMPTY&gt;


#### Response {#LogFlusher.WaitUntilFlushed_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LogFlusher_WaitUntilFlushed_Result'>LogFlusher_WaitUntilFlushed_Result</a></code>
            </td>
        </tr>
</table>

## LogSettings {#LogSettings}
*Defined in [fuchsia.diagnostics/log_settings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/log_settings.fidl;l=34)*
<p>This protocol allows clients to modify the logging behavior of components
in the system.</p>


### SetComponentInterest {#LogSettings.SetComponentInterest}

<p>Requests a change in interest for the matched components.</p>
<p>Each component holds a set of requested interests.</p>
<p>When a new request on LogSettings#SetComponentInterest is received,
the sets for matched components receive the new minimum interest.
If the interest is less than the previous minimum interest, then a
<code>SetComponentInterest</code> request is sent with the new minimum interest.</p>
<p>If a connection to <code>LogSettings</code> sends another <code>SetComponentInterest</code>
request, its previous interest request will be undone.</p>
<p>When the connection to <code>LogSettings</code> is finished, the interests are
undone, unless persist is set to true. Each matched component minimum
interest is updated with the new minimum interest in the set.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>



#### Request {#LogSettings.SetComponentInterest_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LogSettingsSetComponentInterestRequest'>LogSettingsSetComponentInterestRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#LogSettings.SetComponentInterest_Response}

&lt;EMPTY&gt;

## LogStream {#LogStream}
*Defined in [fuchsia.diagnostics/log_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/log_stream.fidl;l=44)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Connect {#LogStream.Connect}

<p>Enables clients to stream all logs stored in the Archivist.
Expects a datagram or stream socket handle that can be written to.
If subscribe_to_manifest is used, a stream socket is required,
otherwise either a stream or datagram socket can be used.</p>
<p>Logs will be written in the original FXT format with two additional
arguments appended at the end of the record depending on the options
passed:</p>
<pre><code> - `$__moniker`: the moniker of the component that emitted the log.
 - `$__url`: the URL of the component that emitted the log.
 - `$__rolled_out`: the number of logs that were rolled out from the
   buffer before this one.
</code></pre>



#### Request {#LogStream.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>opts</code></td>
            <td>
                <code><a class='link' href='#LogStreamOptions'>LogStreamOptions</a></code>
            </td>
        </tr>
</table>


## Sample {#Sample}
*Defined in [fuchsia.diagnostics/sample.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/sample.fidl;l=162)*
<p>Configure Archivist to alert you periodically about the state of data
provided via <code>SampleParameters</code>.</p>
<p>If the given configuration results in a hit, a <code>BatchIterator</code> is sent
over the <code>sink</code> provided. That iterator may be drained, and then the
<code>sink</code> will go quiet until the next hit.</p>
<p>Archivist does not inform the client which data result in a success,
because it has not inherent advantaged ability to do so. Clients who
need to know which data was queried should cache their selectors and
use <code>selectors::select_from_hierarchy</code> (or similar in C++).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Commit {#Sample.Commit}

<p><code>Commit</code> returns errors quickly, as all configuration is validated
before the first sample is taken.</p>



#### Request {#Sample.Commit_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>sink</code></td>
            <td>
                <code>client_end:<a class='link' href='#SampleSink'>SampleSink</a></code>
            </td>
        </tr>
</table>


#### Response {#Sample.Commit_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sample_Commit_Result'>Sample_Commit_Result</a></code>
            </td>
        </tr>
</table>

### Set {#Sample.Set}

<p>Add sample parameters.</p>
<p>Since this is limited by channel size, this API paginates at 300
items. That should fit in a channel unless a selector is particularly
gigantic.</p>
<p>Use <code>Commit</code> to indicate that all samples are sent over.</p>



#### Request {#Sample.Set_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>sample_parameters</code></td>
            <td>
                <code><a class='link' href='#SampleParameters'>SampleParameters</a></code>
            </td>
        </tr>
</table>


## SampleSink {#SampleSink}
*Defined in [fuchsia.diagnostics/sample.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/sample.fidl;l=65)*
<p><code>SampleSink</code> is served by the client, in order to be notified when samples
are ready.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### OnNowOrNever {#SampleSink.OnNowOrNever}

<p><code>OnNowOrNever</code> initiates a final sample of all data in this server, and
exits after the next <code>OnSampleReadied</code> event is drained.</p>
<p>It ignores polling periods but not diffing behavior.</p>




#### Response {#SampleSink.OnNowOrNever_Response}

&lt;EMPTY&gt;

### OnSampleReadied {#SampleSink.OnSampleReadied}




#### Request {#SampleSink.OnSampleReadied_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#SampleSinkResult'>SampleSinkResult</a></code>
            </td>
        </tr>
</table>


## SystemActivityMonitor {#SystemActivityMonitor}
*Defined in [fuchsia.diagnostics/system_activity_monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/system_activity_monitor.fidl;l=22)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNextEvent {#SystemActivityMonitor.GetNextEvent}

<p>Blocks until a system activity event (e.g. CPU boost starting or ending)
occurs, returning the event.</p>



#### Request {#SystemActivityMonitor.GetNextEvent_Request}

&lt;EMPTY&gt;


#### Response {#SystemActivityMonitor.GetNextEvent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SystemActivityMonitor_GetNextEvent_Result'>SystemActivityMonitor_GetNextEvent_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### All  {#All data-text="All"}
*Defined in [fuchsia.diagnostics/selector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/selector.fidl;l=146)*

&lt;EMPTY&gt;

### ArchiveAccessor_StreamDiagnosticsToSocket_Response  {#ArchiveAccessor_StreamDiagnosticsToSocket_Response data-text="ArchiveAccessor_StreamDiagnosticsToSocket_Response"}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=196)*

&lt;EMPTY&gt;

### ArchiveAccessor_WaitForReady_Response  {#ArchiveAccessor_WaitForReady_Response data-text="ArchiveAccessor_WaitForReady_Response"}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=201)*

&lt;EMPTY&gt;

### BatchIterator_GetNext_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BatchIterator_GetNext_Response data-text="BatchIterator_GetNext_Response"}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=231)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BatchIterator_GetNext_Response.batch">
            <td><code>batch</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#FormattedContent'>FormattedContent</a>&gt;:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BatchIterator_WaitForReady_Response  {#BatchIterator_WaitForReady_Response data-text="BatchIterator_WaitForReady_Response"}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=238)*

&lt;EMPTY&gt;

### LogFlusher_WaitUntilFlushed_Response  {#LogFlusher_WaitUntilFlushed_Response data-text="LogFlusher_WaitUntilFlushed_Response"}
*Defined in [fuchsia.diagnostics/log_flush.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/log_flush.fidl;l=25)*

&lt;EMPTY&gt;

### LogInterestSelector  {#LogInterestSelector data-text="LogInterestSelector"}
*Defined in [fuchsia.diagnostics/log_settings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/log_settings.fidl;l=23)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="LogInterestSelector.selector">
            <td><code>selector</code></td>
            <td>
                <code><a class='link' href='#ComponentSelector'>ComponentSelector</a></code>
            </td>
            <td><p>Matches the components for which the interest will be requested.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="LogInterestSelector.interest">
            <td><code>interest</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics.types/'>fuchsia.diagnostics.types</a>/<a class='link' href='../fuchsia.diagnostics.types/#Interest'>Interest</a></code>
            </td>
            <td><p>The interest level that will be sent to components matching the selector.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### PropertySelector  {#PropertySelector data-text="PropertySelector"}
*Defined in [fuchsia.diagnostics/selector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/selector.fidl;l=101)*
<p>A selector defining a set of nodes to match, and on those matched nodes a set of named
properties to match.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PropertySelector.node_path">
            <td><code>node_path</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StringSelector'>StringSelector</a>&gt;:100</code>
            </td>
            <td><p>A vector of StringSelectors which serve as a pattern matcher
for paths through a hierarchy of named nodes. Each entry in the vector
is a selector for a single named node in a data hierarchy. The vector
of selectors for named nodes, then, defines a selector on paths through the
data hierarchy.</p>
<p>Node paths support wildcarding, which will glob a single level of a
node hierarchy. eg:
root/a/b/<em>/d
will match all nodes named d which are below some child of node b.
root/a/b/c</em>
will match all nodes below b which start with the character "c".</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PropertySelector.target_properties">
            <td><code>target_properties</code></td>
            <td>
                <code><a class='link' href='#StringSelector'>StringSelector</a></code>
            </td>
            <td><p>A StringSelector which serves as a pattern matcher for
string-named properties on a node in a data hierarchy.</p>
<p>target_properties supports wildcarding, which will match against all properties
on any node matched by node_path.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Sample_Commit_Response  {#Sample_Commit_Response data-text="Sample_Commit_Response"}
*Defined in [fuchsia.diagnostics/sample.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/sample.fidl;l=180)*

&lt;EMPTY&gt;

### SubtreeSelector  {#SubtreeSelector data-text="SubtreeSelector"}
*Defined in [fuchsia.diagnostics/selector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/selector.fidl;l=83)*
<p>A selector defining a set of nodes to match, for which the entire subtree including
those nodes are selected.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SubtreeSelector.node_path">
            <td><code>node_path</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StringSelector'>StringSelector</a>&gt;:100</code>
            </td>
            <td><p>A vector of StringSelectors which serve as a pattern matcher
for paths through a hierarchy of named nodes. Each entry in the vector
is a selector for a single named node in a data hierarchy. The vector
of selectors for named nodes, then, defines a selector on paths through the
data hierarchy.</p>
<p>Node paths support wildcarding, which will glob a single level of a
node hierarchy. eg:
root/a/b/<em>/d
will match all nodes named d which are below some child of node b.
root/a/b/c</em>
will match all nodes below b which start with the character "c".</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SystemActivityMonitor_GetNextEvent_Response  {#SystemActivityMonitor_GetNextEvent_Response data-text="SystemActivityMonitor_GetNextEvent_Response"}
*Defined in [fuchsia.diagnostics/system_activity_monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/system_activity_monitor.fidl;l=25)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SystemActivityMonitor_GetNextEvent_Response.event">
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#SystemActivityEvent'>SystemActivityEvent</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### ConfigurationError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConfigurationError data-text="ConfigurationError"}
Type: <code>uint32</code>

*Defined in [fuchsia.diagnostics/sample.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/sample.fidl;l=135)*
<p>ConfigurationError indicates a bad setting in <code>Sample::Set</code>. This value
is returned before the first sample is taken.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConfigurationError.SAMPLE_PERIOD_TOO_SMALL">
<td><h3 id="ConfigurationError.SAMPLE_PERIOD_TOO_SMALL" class="add-link hide-from-toc">SAMPLE_PERIOD_TOO_SMALL</h3></td>
            <td><code>1</code></td>
            <td><p>This indicates that when calculating the sample period, it was less than
<code>MINIMUM_SAMPLE_PERIOD_SECONDS</code>.</p>
</td>
        </tr>
        <tr id="ConfigurationError.SAMPLE_PARAMETERS_INVALID">
<td><h3 id="ConfigurationError.SAMPLE_PARAMETERS_INVALID" class="add-link hide-from-toc">SAMPLE_PARAMETERS_INVALID</h3></td>
            <td><code>2</code></td>
            <td><p>This indicates that there was an invalid setting in <code>SampleParameters</code>.
Check Archivist's logs for more information.</p>
</td>
        </tr>
        <tr id="ConfigurationError.INVALID_SELECTORS">
<td><h3 id="ConfigurationError.INVALID_SELECTORS" class="add-link hide-from-toc">INVALID_SELECTORS</h3></td>
            <td><code>3</code></td>
            <td><p>Indicates that an invalid selector was sent. Check Archivist's logs for more
information.</p>
</td>
        </tr>
</table>

### DataType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DataType data-text="DataType"}
Type: <code>uint8</code>

*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=89)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DataType.INSPECT">
<td><h3 id="DataType.INSPECT" class="add-link hide-from-toc">INSPECT</h3></td>
            <td><code>1</code></td>
            <td><p>Complete inspect hierarchies on the system.</p>
</td>
        </tr>
        <tr id="DataType.LOGS">
<td><h3 id="DataType.LOGS" class="add-link hide-from-toc">LOGS</h3></td>
            <td><code>3</code></td>
            <td><p>Log streams on the system.</p>
</td>
        </tr>
</table>

### Format [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Format data-text="Format"}
Type: <code>uint32</code>

*Defined in [fuchsia.diagnostics/format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/format.fidl;l=10)*
<p>Enum used to specify the output format for
Reader results.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Format.JSON">
<td><h3 id="Format.JSON" class="add-link hide-from-toc">JSON</h3></td>
            <td><code>1</code></td>
            <td><p>Dump read results per the Diagnostics Json
Schema specifications.</p>
</td>
        </tr>
        <tr id="Format.TEXT">
<td><h3 id="Format.TEXT" class="add-link hide-from-toc">TEXT</h3></td>
            <td><code>2</code></td>
            <td><p>Dump read results per the Iquery text specifications.</p>
</td>
        </tr>
        <tr id="Format.CBOR">
<td><h3 id="Format.CBOR" class="add-link hide-from-toc">CBOR</h3></td>
            <td><code>3</code></td>
            <td><p>Dump read results per the Diagnostics CBOR
Schema specifications.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="Format.LEGACY_FXT">
<td><h3 id="Format.LEGACY_FXT" class="add-link hide-from-toc">LEGACY_FXT</h3></td>
            <td><code>4</code></td>
            <td><p>Dump read results per the legacy Diagnostics FXT
Schema specifications. This is only supported
for logs.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="Format.FXT">
<td><h3 id="Format.FXT" class="add-link hide-from-toc">FXT</h3></td>
            <td><code>5</code></td>
            <td><p>Dump read results per the Diagnostics FXT
Schema specifications. This is only supported
for logs.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### PowerEvent [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PowerEvent data-text="PowerEvent"}
Type: <code>uint32</code>

*Defined in [fuchsia.diagnostics/system_activity_monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/system_activity_monitor.fidl;l=8)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PowerEvent.BOOST_START">
<td><h3 id="PowerEvent.BOOST_START" class="add-link hide-from-toc">BOOST_START</h3></td>
            <td><code>1</code></td>
            <td><p>Boost started</p>
</td>
        </tr>
        <tr id="PowerEvent.BOOST_END">
<td><h3 id="PowerEvent.BOOST_END" class="add-link hide-from-toc">BOOST_END</h3></td>
            <td><code>2</code></td>
            <td><p>Boost ended</p>
</td>
        </tr>
</table>

### ReaderError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ReaderError data-text="ReaderError"}
Type: <code>uint32</code>

*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=21)*
<p>Enum describing the potential failure states of the streaming protocol when serving results
to the client over the result iterator.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ReaderError.IO">
<td><h3 id="ReaderError.IO" class="add-link hide-from-toc">IO</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### RuntimeError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RuntimeError data-text="RuntimeError"}
Type: <code>uint32</code>

*Defined in [fuchsia.diagnostics/sample.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/sample.fidl;l=17)*
<p><code>RuntimeError</code> indicates errors that manifest after the Sample server has
begun periodically sampling data. Clients can ignore these errors, though
they could potentially indicate that no <code>SampleReady</code> request will ever arrive,
or that the batch iterator might behave in unexpected ways, such as hanging.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RuntimeError.BATCH_ITERATOR_FAILED">
<td><h3 id="RuntimeError.BATCH_ITERATOR_FAILED" class="add-link hide-from-toc">BATCH_ITERATOR_FAILED</h3></td>
            <td><code>1</code></td>
            <td><p>There was some error when starting a batch iterator server.
Check Archivist's logs for more information.</p>
</td>
        </tr>
</table>

### SampleStrategy [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SampleStrategy data-text="SampleStrategy"}
Type: <code>uint8</code>

*Defined in [fuchsia.diagnostics/sample.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/sample.fidl;l=80)*
<p><code>SampleStrategy</code> instructs Archivist on the circumstances under which you
want to receive data for the given <code>SampleDatum</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SampleStrategy.ON_DIFF">
<td><h3 id="SampleStrategy.ON_DIFF" class="add-link hide-from-toc">ON_DIFF</h3></td>
            <td><code>1</code></td>
            <td><p><code>ON_DIFF</code> causes the server to keep a cache of previous values.
At each sample period, it compares the new value to the old one
and only alerts if there is a change.</p>
</td>
        </tr>
        <tr id="SampleStrategy.ALWAYS">
<td><h3 id="SampleStrategy.ALWAYS" class="add-link hide-from-toc">ALWAYS</h3></td>
            <td><code>2</code></td>
            <td><p><code>ALWAYS</code> alerts at each sample period it finds data, whether it
has changed or not.</p>
<p>Note: it does NOT alert if there is no data at all.</p>
</td>
        </tr>
</table>

### StreamMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StreamMode data-text="StreamMode"}
Type: <code>uint8</code>

*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=73)*
<p>Enum specifying the modes by which a user can connect to and stream diagnostics metrics.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StreamMode.SNAPSHOT">
<td><h3 id="StreamMode.SNAPSHOT" class="add-link hide-from-toc">SNAPSHOT</h3></td>
            <td><code>1</code></td>
            <td><p>The stream will serve a snapshot of the diagnostics data at the time of
connection, then end.</p>
</td>
        </tr>
        <tr id="StreamMode.SNAPSHOT_THEN_SUBSCRIBE">
<td><h3 id="StreamMode.SNAPSHOT_THEN_SUBSCRIBE" class="add-link hide-from-toc">SNAPSHOT_THEN_SUBSCRIBE</h3></td>
            <td><code>2</code></td>
            <td><p>The stream will serve a snapshot of the diagnostics data at the time of
connection, then subsequent calls to the stream will hang until
new diagnostics data is available.</p>
</td>
        </tr>
        <tr id="StreamMode.SUBSCRIBE">
<td><h3 id="StreamMode.SUBSCRIBE" class="add-link hide-from-toc">SUBSCRIBE</h3></td>
            <td><code>3</code></td>
            <td><p>Calls to the stream will hang until new diagnostics data is available. Between calls to
the stream, newly arrived data is buffered.</p>
</td>
        </tr>
</table>


## **TABLES**

### ComponentSelector  {#ComponentSelector data-text="ComponentSelector"}


*Defined in [fuchsia.diagnostics/selector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/selector.fidl;l=70)*
<p>Specifies a pattern of component monikers which
identify components being selected for.</p>
<p>Component selectors support wildcarding, which will glob a single "level" of a
component moniker. eg:
core/&#42;/echo
will match all echo instances running only in realms directly under core, but none
nested further.</p>
<p>Component selectors also support a recursive wildcard, which will glob multiple
"levels" of a component moniker. eg:
core/&#42;&#42;
will match all component instances running under core/ and all descendants of it.
Note that the wildcard does not select core itself. Clients that wish to choose a
subtree including the root should pass two selectors, eg:
core
core/&#42;&#42;
The recursive wildcard is only allowed as the final segment of the selector.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ComponentSelector.moniker_segments">
<td><h3 id="ComponentSelector.moniker_segments" class="add-link hide-from-toc">1</h3></td>
            <td><code>moniker_segments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StringSelector'>StringSelector</a>&gt;:25</code>
            </td>
            <td><p>Vector encoding the a pattern for monikers of components being selected for.
These monikers are child-monikers relative to a "root" hierarchy that the archivist
is aware of.</p>
<p>There must be at least one StringSelector provided, which
specifies the component names that are matched by
the current selector.</p>
</td>
        </tr>
</table>

### LogSettingsSetComponentInterestRequest  {#LogSettingsSetComponentInterestRequest data-text="LogSettingsSetComponentInterestRequest"}


*Defined in [fuchsia.diagnostics/log_settings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/log_settings.fidl;l=76)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LogSettingsSetComponentInterestRequest.selectors">
<td><h3 id="LogSettingsSetComponentInterestRequest.selectors" class="add-link hide-from-toc">1</h3></td>
            <td><code>selectors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LogInterestSelector'>LogInterestSelector</a>&gt;:64</code>
            </td>
            <td><p>List of selectors. Required.</p>
</td>
        </tr>
        <tr id="LogSettingsSetComponentInterestRequest.persist">
<td><h3 id="LogSettingsSetComponentInterestRequest.persist" class="add-link hide-from-toc">2</h3></td>
            <td><code>persist</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not to persist the setting change after disconnection.
Optional. Defaults to false.</p>
</td>
        </tr>
</table>

### LogStreamOptions  {#LogStreamOptions data-text="LogStreamOptions"}


*Defined in [fuchsia.diagnostics/log_stream.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/log_stream.fidl;l=18)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LogStreamOptions.mode">
<td><h3 id="LogStreamOptions.mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#StreamMode'>StreamMode</a></code>
            </td>
            <td><p>What logs to stream through this socket.</p>
</td>
        </tr>
        <tr id="LogStreamOptions.include_moniker">
<td><h3 id="LogStreamOptions.include_moniker" class="add-link hide-from-toc">2</h3></td>
            <td><code>include_moniker</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not to include the moniker in the record arguments.
Default: false</p>
</td>
        </tr>
        <tr id="LogStreamOptions.include_component_url">
<td><h3 id="LogStreamOptions.include_component_url" class="add-link hide-from-toc">3</h3></td>
            <td><code>include_component_url</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not to include the component url in the record arguments.
Default: false</p>
</td>
        </tr>
        <tr id="LogStreamOptions.include_rolled_out">
<td><h3 id="LogStreamOptions.include_rolled_out" class="add-link hide-from-toc">4</h3></td>
            <td><code>include_rolled_out</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not to include the number of rolled out logs in the record
arguments.
Default: false</p>
</td>
        </tr>
        <tr id="LogStreamOptions.subscribe_to_manifest">
<td><h3 id="LogStreamOptions.subscribe_to_manifest" class="add-link hide-from-toc">5</h3></td>
            <td><code>subscribe_to_manifest</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### PerformanceConfiguration  {#PerformanceConfiguration data-text="PerformanceConfiguration"}


*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=108)*
<p>Parameters which configure a diagnostics stream's performance properties.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PerformanceConfiguration.max_aggregate_content_size_bytes">
<td><h3 id="PerformanceConfiguration.max_aggregate_content_size_bytes" class="add-link hide-from-toc">1</h3></td>
            <td><code>max_aggregate_content_size_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Maximum aggregate size of all formatted contents returned by
the batch iterator for a diagnostics stream. If this value is set for a stream
configured in subscribe mode, the stream will terminate when the max size has
been reached.
NOTE: OPTIONAL</p>
</td>
        </tr>
        <tr id="PerformanceConfiguration.batch_retrieval_timeout_seconds">
<td><h3 id="PerformanceConfiguration.batch_retrieval_timeout_seconds" class="add-link hide-from-toc">2</h3></td>
            <td><code>batch_retrieval_timeout_seconds</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Configuration specifying max number of seconds to wait for a single
component to have its diagnostics data "pumped". This value can used
for testing or if you know the component you are interested is in under
heavy load.
If not provided, then PER_COMPONENT_ASYNC_TIMEOUT_SECONDS as defined in
https://fuchsia.googlesource.com/fuchsia/+/refs/heads/master/src/diagnostics/archivist/src/constants.rs
will be used.
NOTE: OPTIONAL</p>
</td>
        </tr>
</table>

### SampleDatum  {#SampleDatum data-text="SampleDatum"}


*Defined in [fuchsia.diagnostics/sample.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/sample.fidl;l=94)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SampleDatum.selector">
<td><h3 id="SampleDatum.selector" class="add-link hide-from-toc">1</h3></td>
            <td><code>selector</code></td>
            <td>
                <code><a class='link' href='#SelectorArgument'>SelectorArgument</a></code>
            </td>
            <td><p>The selector to check.</p>
</td>
        </tr>
        <tr id="SampleDatum.strategy">
<td><h3 id="SampleDatum.strategy" class="add-link hide-from-toc">2</h3></td>
            <td><code>strategy</code></td>
            <td>
                <code><a class='link' href='#SampleStrategy'>SampleStrategy</a></code>
            </td>
            <td><p>The strategy by which the server decides to notify the client.</p>
</td>
        </tr>
        <tr id="SampleDatum.interval_secs">
<td><h3 id="SampleDatum.interval_secs" class="add-link hide-from-toc">3</h3></td>
            <td><code>interval_secs</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#DurationMono'>DurationMono</a></code>
            </td>
            <td><p>The interval at which this datum should be sampled.</p>
<p>Each <code>SampleDatum</code> has its own specified interval. It is preferred to send
as many selectors on one <code>Sample</code> connection as possible, to allow
Archivist to batch requests. However, Archivist will query at a period that
is the greatest common divisor of all intervals. So, balance the desire for
a small number of <code>Sample</code> connections with keeping the intervals compatible.</p>
<p>Example: two data with intervals of 3 and 4 respectively would check for work
every second. Archivist won't actually sample if neither batch is ready, but
it will check.</p>
<p>Example: two data with intervals of 10 and 5 respectively would only check for
work every 5 seconds.</p>
<p>(In practice, the calculated sample period must be valid. See
MINIMUM_SAMPLE_PERIOD_SECONDS above.)</p>
</td>
        </tr>
</table>

### SampleParameters  {#SampleParameters data-text="SampleParameters"}


*Defined in [fuchsia.diagnostics/sample.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/sample.fidl;l=123)*
<p>The data for one Sample server.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SampleParameters.data">
<td><h3 id="SampleParameters.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SampleDatum'>SampleDatum</a>&gt;:100</code>
            </td>
            <td><p>The set of data to sample.</p>
<p>These samples will be batched by the intervals in each SampleDatum.
You should use <code>MAX_SAMPLE_PARAMETERS_PER_SET</code> to paginate inputs; it should
generally be well-sized for most selectors.</p>
</td>
        </tr>
</table>

### SampleReady [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SampleReady data-text="SampleReady"}


*Defined in [fuchsia.diagnostics/sample.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/sample.fidl;l=25)*
<p><code>SampleReady</code> carries the data for a ready-to-consume sample.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SampleReady.batch_iter">
<td><h3 id="SampleReady.batch_iter" class="add-link hide-from-toc">1</h3></td>
            <td><code>batch_iter</code></td>
            <td>
                <code>client_end:<a class='link' href='#BatchIterator'>BatchIterator</a></code>
            </td>
            <td><p><code>batch_iter</code> is the <code>BatchIterator</code> over the set of data.</p>
</td>
        </tr>
        <tr id="SampleReady.seconds_since_start">
<td><h3 id="SampleReady.seconds_since_start" class="add-link hide-from-toc">2</h3></td>
            <td><code>seconds_since_start</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#DurationMono'>DurationMono</a></code>
            </td>
            <td><p><code>seconds_since_start</code> is <code>ticks &#42; interval_secs</code> for the current
polling period.</p>
<p>This can be used to check whether a value in the batch corresponds
to a <code>SampleDatum</code>, assuming you have not registered the same selector
with different <code>SampleStrategy</code> types. The procedure is:</p>
<ol>
<li>Resolve <code>batch_iter</code> into a set of Inspect hierarchies.</li>
<li>Filter the set of <code>SampleDatum</code>s committed to this server with
the predicate <code>seconds_since_start % datum.interval_secs == 0</code>.</li>
<li>Any selector from the filtered <code>SampleDatum</code>s that matches data
in the resolved Inspect hierarchies is valid.</li>
</ol>
<p>If you DO have one selector registered twice with different strategies,
you must maintain a local cache and check the value yourself.</p>
</td>
        </tr>
</table>

### Selector  {#Selector data-text="Selector"}


*Defined in [fuchsia.diagnostics/selector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/selector.fidl;l=162)*
<p>Structured selector containing all required information for pattern-matching onto
string-named properties owned by nodes in a data hierarchy, where data hierarchies belong
to specific components.</p>
<p>These selectors are represented in text form as three segments, colon delimited,
specifying:
&lt;component_moniker&gt;:&lt;node_selector&gt;:&lt;property_selector&gt;
Examples:
Property selection:
realm1/realm2/echo:root/active_users:user_count</p>
<pre><code>Subtree selection:
     realm1/realm2/echo:root/active_users
</code></pre>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Selector.component_selector">
<td><h3 id="Selector.component_selector" class="add-link hide-from-toc">1</h3></td>
            <td><code>component_selector</code></td>
            <td>
                <code><a class='link' href='#ComponentSelector'>ComponentSelector</a></code>
            </td>
            <td><p>The selector defining a pattern of component monikers to match
against.</p>
</td>
        </tr>
        <tr id="Selector.tree_selector">
<td><h3 id="Selector.tree_selector" class="add-link hide-from-toc">2</h3></td>
            <td><code>tree_selector</code></td>
            <td>
                <code><a class='link' href='#TreeSelector'>TreeSelector</a></code>
            </td>
            <td><p>The selector defining data hierarchy properties to match against
within the data hierarchies owned by components matched by
<code>component_selector</code>.</p>
</td>
        </tr>
        <tr id="Selector.tree_names">
<td><h3 id="Selector.tree_names" class="add-link hide-from-toc">3</h3></td>
            <td><code>tree_names</code></td>
            <td>
                <code><a class='link' href='#TreeNames'>TreeNames</a></code>
            </td>
            <td><p>A set of fuchsia.inspect.Tree names to filter with before applying
hierarchy/property selectors.</p>
<p>Omitting a name-filter is equivalent to TreeNames::some(["root"]).
Note that "root" is the default tree name.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 22</span></div>
</td>
        </tr>
</table>

### StreamParameters  {#StreamParameters data-text="StreamParameters"}


*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=128)*
<p>Parameters needed to configure a stream of diagnostics information.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StreamParameters.data_type">
<td><h3 id="StreamParameters.data_type" class="add-link hide-from-toc">1</h3></td>
            <td><code>data_type</code></td>
            <td>
                <code><a class='link' href='#DataType'>DataType</a></code>
            </td>
            <td><p>A [fuchsia.diagnostics/DataType] that specifies the diagnostics data type
to stream to the client.
NOTE: REQUIRED</p>
</td>
        </tr>
        <tr id="StreamParameters.stream_mode">
<td><h3 id="StreamParameters.stream_mode" class="add-link hide-from-toc">2</h3></td>
            <td><code>stream_mode</code></td>
            <td>
                <code><a class='link' href='#StreamMode'>StreamMode</a></code>
            </td>
            <td><p>A [fuchsia.diagnostics/StreamMode] that specifies how the
streaming server provides streamed results.
NOTE: REQUIRED</p>
</td>
        </tr>
        <tr id="StreamParameters.format">
<td><h3 id="StreamParameters.format" class="add-link hide-from-toc">3</h3></td>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#Format'>Format</a></code>
            </td>
            <td><p>A [fuchsia.diagnostics/Format] that specifies how to format the returned
diagnostics data.
NOTE: REQUIRED</p>
</td>
        </tr>
        <tr id="StreamParameters.client_selector_configuration">
<td><h3 id="StreamParameters.client_selector_configuration" class="add-link hide-from-toc">4</h3></td>
            <td><code>client_selector_configuration</code></td>
            <td>
                <code><a class='link' href='#ClientSelectorConfiguration'>ClientSelectorConfiguration</a></code>
            </td>
            <td><p>Configuration specifying what results the client wants returned from their
connection. The client can request a specific subset of data using a vector
of provided selectors, or can specify that they want all available data.
NOTE: REQUIRED</p>
</td>
        </tr>
        <tr id="StreamParameters.batch_retrieval_timeout_seconds">
<td><h3 id="StreamParameters.batch_retrieval_timeout_seconds" class="add-link hide-from-toc">5</h3></td>
            <td><code>batch_retrieval_timeout_seconds</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Configuration specifying max number of seconds to wait for a single
component to have its diagnostics data "pumped". This value can used
for testing or if you know the component you are interested is in under
heavy load.
If not provided, then PER_COMPONENT_ASYNC_TIMEOUT_SECONDS as defined in
https://fuchsia.googlesource.com/fuchsia/+/refs/heads/master/src/diagnostics/archivist/src/constants.rs
will be used.
NOTE: OPTIONAL</p>
</td>
        </tr>
        <tr id="StreamParameters.performance_configuration">
<td><h3 id="StreamParameters.performance_configuration" class="add-link hide-from-toc">6</h3></td>
            <td><code>performance_configuration</code></td>
            <td>
                <code><a class='link' href='#PerformanceConfiguration'>PerformanceConfiguration</a></code>
            </td>
            <td><p>Parameters which configure a diagnostics stream's performance properties.
NOTE: OPTIONAL</p>
</td>
        </tr>
</table>


## **UNIONS**

### ArchiveAccessor_StreamDiagnosticsToSocket_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ArchiveAccessor_StreamDiagnosticsToSocket_Result data-text="ArchiveAccessor_StreamDiagnosticsToSocket_Result"}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=196)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ArchiveAccessor_StreamDiagnosticsToSocket_Result.response">
<td><h3 id="ArchiveAccessor_StreamDiagnosticsToSocket_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ArchiveAccessor_StreamDiagnosticsToSocket_Response'>ArchiveAccessor_StreamDiagnosticsToSocket_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ArchiveAccessor_StreamDiagnosticsToSocket_Result.framework_err">
<td><h3 id="ArchiveAccessor_StreamDiagnosticsToSocket_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ArchiveAccessor_WaitForReady_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ArchiveAccessor_WaitForReady_Result data-text="ArchiveAccessor_WaitForReady_Result"}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=201)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ArchiveAccessor_WaitForReady_Result.response">
<td><h3 id="ArchiveAccessor_WaitForReady_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ArchiveAccessor_WaitForReady_Response'>ArchiveAccessor_WaitForReady_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ArchiveAccessor_WaitForReady_Result.framework_err">
<td><h3 id="ArchiveAccessor_WaitForReady_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### BatchIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BatchIterator_GetNext_Result data-text="BatchIterator_GetNext_Result"}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=231)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BatchIterator_GetNext_Result.response">
<td><h3 id="BatchIterator_GetNext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BatchIterator_GetNext_Response'>BatchIterator_GetNext_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BatchIterator_GetNext_Result.err">
<td><h3 id="BatchIterator_GetNext_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ReaderError'>ReaderError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BatchIterator_GetNext_Result.framework_err">
<td><h3 id="BatchIterator_GetNext_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### BatchIterator_WaitForReady_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#BatchIterator_WaitForReady_Result data-text="BatchIterator_WaitForReady_Result"}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=238)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BatchIterator_WaitForReady_Result.response">
<td><h3 id="BatchIterator_WaitForReady_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BatchIterator_WaitForReady_Response'>BatchIterator_WaitForReady_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BatchIterator_WaitForReady_Result.framework_err">
<td><h3 id="BatchIterator_WaitForReady_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ClientSelectorConfiguration [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ClientSelectorConfiguration data-text="ClientSelectorConfiguration"}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=96)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ClientSelectorConfiguration.selectors">
<td><h3 id="ClientSelectorConfiguration.selectors" class="add-link hide-from-toc">1</h3></td>
            <td><code>selectors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SelectorArgument'>SelectorArgument</a>&gt;</code>
            </td>
            <td><p>A vector of [fuchsia.diagnostics/SelectorArgument] which
provide additional filters to scope data streams with. An empty vector is considered
a misconfiguration and will result in an epitaph signaling incorrect parameters.</p>
</td>
        </tr>
        <tr id="ClientSelectorConfiguration.select_all">
<td><h3 id="ClientSelectorConfiguration.select_all" class="add-link hide-from-toc">2</h3></td>
            <td><code>select_all</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>select_all must be true if set, and specifies that the client wants to retrieve
all data that their connection is able to expose.</p>
</td>
        </tr>
</table>

### FormattedContent [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#FormattedContent data-text="FormattedContent"}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=45)*
<p>A fidl union containing a complete hierarchy of structured diagnostics
data, such that the content can be parsed into a file by itself.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FormattedContent.json">
<td><h3 id="FormattedContent.json" class="add-link hide-from-toc">1</h3></td>
            <td><code>json</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td><p>A diagnostics schema encoded as json.
The VMO will contain up to 1mb of diagnostics data.</p>
</td>
        </tr>
        <tr id="FormattedContent.cbor">
<td><h3 id="FormattedContent.cbor" class="add-link hide-from-toc">3</h3></td>
            <td><code>cbor</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>A diagnostics schema encoded as cbor.
The VMO will contain up to 1mb of diagnostics data.
The size will be in ZX_PROP_VMO_CONTENT_SIZE.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="FormattedContent.fxt">
<td><h3 id="FormattedContent.fxt" class="add-link hide-from-toc">4</h3></td>
            <td><code>fxt</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>A diagnostics schema encoded as FXT.
This is only valid for logs data.
The VMO will contain up to PerformanceConfiguration/max_aggregate_content_size_bytes
of diagnostics data, or 1mb if not specified.
The size will be in ZX_PROP_VMO_CONTENT_SIZE.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### LogFlusher_WaitUntilFlushed_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#LogFlusher_WaitUntilFlushed_Result data-text="LogFlusher_WaitUntilFlushed_Result"}
*Defined in [fuchsia.diagnostics/log_flush.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/log_flush.fidl;l=25)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="LogFlusher_WaitUntilFlushed_Result.response">
<td><h3 id="LogFlusher_WaitUntilFlushed_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LogFlusher_WaitUntilFlushed_Response'>LogFlusher_WaitUntilFlushed_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="LogFlusher_WaitUntilFlushed_Result.framework_err">
<td><h3 id="LogFlusher_WaitUntilFlushed_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SampleSinkResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SampleSinkResult data-text="SampleSinkResult"}
*Defined in [fuchsia.diagnostics/sample.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/sample.fidl;l=48)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SampleSinkResult.ready">
<td><h3 id="SampleSinkResult.ready" class="add-link hide-from-toc">1</h3></td>
            <td><code>ready</code></td>
            <td>
                <code><a class='link' href='#SampleReady'>SampleReady</a></code>
            </td>
            <td><p><code>SampleReady</code> provides a <code>BatchIterator</code> for the client containing all
ready samples.</p>
<p>This will include all <code>SampleStrategy::ALWAYS</code> samples and all
<code>SampleStrategy::ON_DIFF</code> for which there was a changed value.</p>
</td>
        </tr>
        <tr id="SampleSinkResult.error">
<td><h3 id="SampleSinkResult.error" class="add-link hide-from-toc">2</h3></td>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#RuntimeError'>RuntimeError</a></code>
            </td>
            <td><p><code>error</code> provides an interface for receiving runtime errors from the
sample server.</p>
</td>
        </tr>
</table>

### Sample_Commit_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Sample_Commit_Result data-text="Sample_Commit_Result"}
*Defined in [fuchsia.diagnostics/sample.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/sample.fidl;l=180)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sample_Commit_Result.response">
<td><h3 id="Sample_Commit_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sample_Commit_Response'>Sample_Commit_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sample_Commit_Result.err">
<td><h3 id="Sample_Commit_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ConfigurationError'>ConfigurationError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sample_Commit_Result.framework_err">
<td><h3 id="Sample_Commit_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SelectorArgument [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SelectorArgument data-text="SelectorArgument"}
*Defined in [fuchsia.diagnostics/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=29)*
<p>Argument used for Archive selectors, can be either the pre-parsed
fidl struct or string representation.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SelectorArgument.structured_selector">
<td><h3 id="SelectorArgument.structured_selector" class="add-link hide-from-toc">1</h3></td>
            <td><code>structured_selector</code></td>
            <td>
                <code><a class='link' href='#Selector'>Selector</a></code>
            </td>
            <td><p>A Selector defining a pattern-matcher which selects for components within a hierarchy
and properties in a data hierarchy namespaced by component.</p>
</td>
        </tr>
        <tr id="SelectorArgument.raw_selector">
<td><h3 id="SelectorArgument.raw_selector" class="add-link hide-from-toc">2</h3></td>
            <td><code>raw_selector</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>A raw string representing a [fuchsia.diagnostics/Selector].
The Selector defines a pattern-matcher which selects for components within a hierarchy
and properties in a data hierarchy namespaced by component.
NOTE: All StringSelectors parsed from the raw_selector will be interpreted in
string_pattern mode, giving significance to special characters.
See https://fuchsia.dev/fuchsia-src/reference/diagnostics/selectors for more information</p>
</td>
        </tr>
</table>

### StringSelector [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StringSelector data-text="StringSelector"}
*Defined in [fuchsia.diagnostics/selector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/selector.fidl;l=28)*
<p>StringSelector is an union defining different ways to describe a pattern to match
strings against.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StringSelector.string_pattern">
<td><h3 id="StringSelector.string_pattern" class="add-link hide-from-toc">1</h3></td>
            <td><code>string_pattern</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>This is a provided string that defines a pattern to
match against. The parser treats asterisks (&#42;), colons (:) and backslashes
() as special characters.</p>
<p>If you wish to match against literal asterisks (&#42;), they must be escaped.
If you wish to match against literal backslashes (), they must be escaped.
If you wish to match against literal colons (:), they must be escaped.</p>
<p>eg: abc will match any string with the exact name "abc".
eg: a&#42; will match any string with the exact name "a&#42;".
eg: a\&#42; will match any that starts with exactly "a".
eg: a&#42; will match any string that starts with "a".
eg: a<em>b will match any string that starts with a and ends with b.
eg: a</em>b&#42;c will match any string that starts with a and ends with c, with <code>b</code>
in the middle.</p>
<p>In addition, the "&#42;&#42;" literal is treated as a special sequence that may match
multiple levels in a component selector only. See |ComponentSelector| for
details.</p>
</td>
        </tr>
        <tr id="StringSelector.exact_match">
<td><h3 id="StringSelector.exact_match" class="add-link hide-from-toc">2</h3></td>
            <td><code>exact_match</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td></td>
        </tr>
</table>

### SystemActivityEvent [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SystemActivityEvent data-text="SystemActivityEvent"}
*Defined in [fuchsia.diagnostics/system_activity_monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/system_activity_monitor.fidl;l=16)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SystemActivityEvent.power_event">
<td><h3 id="SystemActivityEvent.power_event" class="add-link hide-from-toc">1</h3></td>
            <td><code>power_event</code></td>
            <td>
                <code><a class='link' href='#PowerEvent'>PowerEvent</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SystemActivityMonitor_GetNextEvent_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SystemActivityMonitor_GetNextEvent_Result data-text="SystemActivityMonitor_GetNextEvent_Result"}
*Defined in [fuchsia.diagnostics/system_activity_monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/system_activity_monitor.fidl;l=25)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SystemActivityMonitor_GetNextEvent_Result.response">
<td><h3 id="SystemActivityMonitor_GetNextEvent_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SystemActivityMonitor_GetNextEvent_Response'>SystemActivityMonitor_GetNextEvent_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SystemActivityMonitor_GetNextEvent_Result.framework_err">
<td><h3 id="SystemActivityMonitor_GetNextEvent_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### TreeNames [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TreeNames data-text="TreeNames"}
*Defined in [fuchsia.diagnostics/selector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/selector.fidl;l=140)*
<p>TreeNames are the set of names of fuchsia.inspect.Trees for a component that
were parsed out of a selector. The hierarchy and property selector portions
will only be applied to trees that match this set.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 22</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TreeNames.some">
<td><h3 id="TreeNames.some" class="add-link hide-from-toc">1</h3></td>
            <td><code>some</code></td>
            <td>
                <code>vector&lt;string:1024&gt;</code>
            </td>
            <td><p>A specified subset of tree names.</p>
</td>
        </tr>
        <tr id="TreeNames.all">
<td><h3 id="TreeNames.all" class="add-link hide-from-toc">2</h3></td>
            <td><code>all</code></td>
            <td>
                <code><a class='link' href='#All'>All</a></code>
            </td>
            <td><p>All of the available trees. Equivalent to listing all of the names of
trees.</p>
</td>
        </tr>
</table>

### TreeSelector [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TreeSelector data-text="TreeSelector"}
*Defined in [fuchsia.diagnostics/selector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/selector.fidl;l=126)*
<p>TreeSelector represents a selection request on a hierarchy of named nodes, with
named properties on those nodes.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TreeSelector.subtree_selector">
<td><h3 id="TreeSelector.subtree_selector" class="add-link hide-from-toc">1</h3></td>
            <td><code>subtree_selector</code></td>
            <td>
                <code><a class='link' href='#SubtreeSelector'>SubtreeSelector</a></code>
            </td>
            <td><p>A selector defining a set of nodes to match, for which the entire subtree including
those nodes are selected.</p>
</td>
        </tr>
        <tr id="TreeSelector.property_selector">
<td><h3 id="TreeSelector.property_selector" class="add-link hide-from-toc">2</h3></td>
            <td><code>property_selector</code></td>
            <td>
                <code><a class='link' href='#PropertySelector'>PropertySelector</a></code>
            </td>
            <td><p>A selector defining a set of nodes to match, and on those matched nodes a set of named
propperties to match.</p>
</td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="COMPONENT_URL_ARG_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/log_stream.fidl;l=12">COMPONENT_URL_ARG_NAME</a></td>
                    <td><code>$__url</code></td>
                    <td><code>String</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAXIMUM_ENTRIES_PER_BATCH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=15">MAXIMUM_ENTRIES_PER_BATCH</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The size 64 was chosen because entries in batches are handles to
VMOs and there is a limit of 64 handles per fidl message.</p>
</td>
        </tr>
        <tr id="MAXIMUM_RAW_SELECTOR_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/reader.fidl;l=11">MAXIMUM_RAW_SELECTOR_LENGTH</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The size bound of 1024 is a reasonably low size restriction that meets most
canonical selectors we've ecountered.</p>
</td>
        </tr>
        <tr id="MAX_DATA_HIERARCHY_DEPTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/selector.fidl;l=24">MAX_DATA_HIERARCHY_DEPTH</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_LOG_SELECTORS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/log_settings.fidl;l=10">MAX_LOG_SELECTORS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Max number of LogInterestSelectors that can be specified via a listener.</p>
</td>
        </tr>
        <tr id="MAX_MONIKER_SEGMENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/selector.fidl;l=20">MAX_MONIKER_SEGMENTS</a></td>
                <td>
                    <code>25</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_SAMPLE_PARAMETERS_PER_SET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/sample.fidl;l=10">MAX_SAMPLE_PARAMETERS_PER_SET</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of parameters that can be sent in one <code>Set</code> call.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_STRING_SELECTOR_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/selector.fidl;l=16">MAX_STRING_SELECTOR_LENGTH</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint16</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
        <tr id="MONIKER_ARG_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/log_stream.fidl;l=9">MONIKER_ARG_NAME</a></td>
                    <td><code>$__moniker</code></td>
                    <td><code>String</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="ROLLED_OUT_ARG_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics/log_stream.fidl;l=15">ROLLED_OUT_ARG_NAME</a></td>
                    <td><code>$__rolled_out</code></td>
                    <td><code>String</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
