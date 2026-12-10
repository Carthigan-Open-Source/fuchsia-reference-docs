<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.debugger

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>


## **PROTOCOLS**

## AgentIterator {#AgentIterator}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=347)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#AgentIterator.GetNext}




#### Request {#AgentIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#AgentIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>agents</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Agent'>Agent</a>&gt;</code>
            </td>
        </tr>
</table>

## AttachedProcessIterator {#AttachedProcessIterator}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=11)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#AttachedProcessIterator.GetNext}




#### Request {#AttachedProcessIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#AttachedProcessIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>process_names</code></td>
            <td>
                <code>vector&lt;string:32&gt;</code>
            </td>
        </tr>
</table>

## DebugAgent {#DebugAgent}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=241)*


### AttachTo {#DebugAgent.AttachTo}

<p>Use the given filter to attach to any existing or subsequently created
components. This method will return the number of matches that were
present at the time of calling this method. All attached processes will
be detached when this agent is destroyed.</p>
<p>|filter| will be inspected for validity, with corresponding errors
returned. If the filter is invalid, no attaches will occur and the
filter will not be installed.</p>
<p>|num_matches| will contain the number of matches that were found
immediately upon filter installation if there was no error, that is, the
number of processes immediately within (or recursively in this realm, if
the option is specified) this component's corresponding job. Note that
filters may be installed <em>before</em> any components are actually resolved
and matched, so this number may be 0. This return value may be safely
ignored.</p>
<p>Invalid filters will return an error, see Filter above for details on
how to construct a filter.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#DebugAgent.AttachTo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pattern</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#FilterType'>FilterType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#FilterOptions'>FilterOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#DebugAgent.AttachTo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_AttachTo_Result'>DebugAgent_AttachTo_Result</a></code>
            </td>
        </tr>
</table>

### Connect {#DebugAgent.Connect}

<p>Hand the DebugAgent a socket that connects it to the debugger. This
will return ZX_ERR_ALREADY_BOUND if a connection already exists. When
the socket is closed, the DebugAgent will exit.</p>



#### Request {#DebugAgent.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
</table>


#### Response {#DebugAgent.Connect_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_Connect_Result'>DebugAgent_Connect_Result</a></code>
            </td>
        </tr>
</table>

### Dump {#DebugAgent.Dump}

<p>Collect a Zircon core dump of the process or job identified by |target|
and stream the zstd-compressed payload to |socket|: a zstd-compressed
ELF core (<code>ET_CORE</code>) for a process target, or a zstd-compressed <code>ar</code> job
archive for a job target.</p>
<p>Clients must drain |socket| concurrently with this call so the socket
buffer does not fill and stall collection. Closing the client end of
|socket| cancels an in-progress dump.</p>
<p>The server always closes |socket| before replying, both on success and
on error. Clients must discard any partial bytes read from |socket| if
|Dump| returns an error.</p>
<p>A dump of a large job can take several minutes. Clients must not use a
short timeout for this call.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#DebugAgent.Dump_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#DumpTarget'>DumpTarget</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#DumpOptions'>DumpOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
</table>


#### Response {#DebugAgent.Dump_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_Dump_Result'>DebugAgent_Dump_Result</a></code>
            </td>
        </tr>
</table>

### GetAttachedProcesses {#DebugAgent.GetAttachedProcesses}

<p>Iterator over all processes that this agent is attached to. Note this is
not the same as the set of installed filters, but rather the set of
filters that matched and were later successfully attached.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#DebugAgent.GetAttachedProcesses_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#AttachedProcessIterator'>AttachedProcessIterator</a></code>
            </td>
        </tr>
</table>


### GetMinidumps {#DebugAgent.GetMinidumps}

<p>Collect minidumps for all attached processes. |options| may contain a
filter to reduce the number of minidumps that are yielded by the
iterator.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#DebugAgent.GetMinidumps_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#MinidumpOptions'>MinidumpOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#MinidumpIterator'>MinidumpIterator</a></code>
            </td>
        </tr>
</table>


#### Response {#DebugAgent.GetMinidumps_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_GetMinidumps_Result'>DebugAgent_GetMinidumps_Result</a></code>
            </td>
        </tr>
</table>

### GetProcessInfo {#DebugAgent.GetProcessInfo}

<p>The given server_end of the iterator will iterate over all threads, of
all attached processes. The options parameter may be passed to filter
the already attached processes and to express interest in what should be
yielded by the iterator. Including a filter is recommended if DebugAgent
is attached to a large number of processes. Note that this filter will
not cause any new processes to be attached and will not be saved after
this method returns. It is purely to reduce the bounds of the iterator.
The threads will be suspended for the duration of information capture,
which could be interrupted by other system processes, see
|ProcessInfoIterator| for an example.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#DebugAgent.GetProcessInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#GetProcessInfoOptions'>GetProcessInfoOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#ProcessInfoIterator'>ProcessInfoIterator</a></code>
            </td>
        </tr>
</table>


#### Response {#DebugAgent.GetProcessInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_GetProcessInfo_Result'>DebugAgent_GetProcessInfo_Result</a></code>
            </td>
        </tr>
</table>

### OnFatalException {#DebugAgent.OnFatalException}

<p>Report exceptions to clients. If no debug_ipc clients are connected, the
exception will be immediately released, which may result in the process
crashing.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>




#### Response {#DebugAgent.OnFatalException_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DebugAgentOnFatalExceptionRequest'>DebugAgentOnFatalExceptionRequest</a></code>
            </td>
        </tr>
</table>

## Launcher {#Launcher}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=368)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetAgents {#Launcher.GetAgents}

<p>Iterator over all DebugAgent instances.</p>



#### Request {#Launcher.GetAgents_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#AgentIterator'>AgentIterator</a></code>
            </td>
        </tr>
</table>


### Launch {#Launcher.Launch}

<p>Launch a new instance of DebugAgent listening on |agent|. The DebugAgent
will exit upon closing the corresponding client_end of this channel.
Clients must not close the channel until the debugging session is
completed.</p>



#### Request {#Launcher.Launch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>agent</code></td>
            <td>
                <code>server_end:<a class='link' href='#DebugAgent'>DebugAgent</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LaunchOptions'>LaunchOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Launcher.Launch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Launcher_Launch_Result'>Launcher_Launch_Result</a></code>
            </td>
        </tr>
</table>

## MinidumpIterator {#MinidumpIterator}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=170)*
<p>An iterator that collects and returns a minidump for a set of processes. An
empty VMO will be returned when there are no more processes.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#MinidumpIterator.GetNext}




#### Request {#MinidumpIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#MinidumpIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#MinidumpIterator_GetNext_Result'>MinidumpIterator_GetNext_Result</a></code>
            </td>
        </tr>
</table>

## ProcessInfoIterator {#ProcessInfoIterator}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=84)*
<p>Collects details from all threads of all attached processes. The exact
details that are yielded from the iterator are controlled via
ThreadDetailsInterest passed to |GetProcessInfo|. The iterator will yield an
empty vector after all attached process' threads have been iterated. It is
an error if there are no processes supplied to this iterator, which could be
from too restrictive of a filter passed to |GetProcessInfo| or DebugAgent is
not attached to anything.</p>
<p>This iteration is inherently racy, there is no way for DebugAgent to prevent
other system entities from causing a process or thread to disappear while we
are traversing them, so it's possible for this iterator to return errors
when those threads or processes have been destroyed. These are not fatal
errors, but can happen multiple times in one iteration.</p>
<p>For example, take this process structure, and assume DebugAgent is attached
to everything:</p>
<p>pr: "process-1" 1234
t: "pr1234-t1" 1
t: "pr1234-t2" 2
pr: "process-2" 2345
t: "pr2345-t1" 3</p>
<p>If "process-1" is killed after "pr1234-t1" is yielded, but before
"pr1234-t2" is yielded, a THREAD_GONE error will be returned on the next
|GetNext| call. Calling |GetNext| again will yield "pr2345-t1".</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#ProcessInfoIterator.GetNext}

<p>Collects information about the next attached thread. There is no
guarantee of order of processes, but all threads from a given process
will be iterated before another process's threads.</p>



#### Request {#ProcessInfoIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#ProcessInfoIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProcessInfoIterator_GetNext_Result'>ProcessInfoIterator_GetNext_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Agent [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Agent data-text="Agent"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=341)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Agent.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#child_name'>child_name</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Agent.client_end">
            <td><code>client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#DebugAgent'>DebugAgent</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DebugAgent_AttachTo_Response  {#DebugAgent_AttachTo_Response data-text="DebugAgent_AttachTo_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=277)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DebugAgent_AttachTo_Response.num_matches">
            <td><code>num_matches</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DebugAgent_Connect_Response  {#DebugAgent_Connect_Response data-text="DebugAgent_Connect_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=247)*

&lt;EMPTY&gt;

### DebugAgent_Dump_Response  {#DebugAgent_Dump_Response data-text="DebugAgent_Dump_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=326)*

&lt;EMPTY&gt;

### DebugAgent_GetMinidumps_Response  {#DebugAgent_GetMinidumps_Response data-text="DebugAgent_GetMinidumps_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=304)*

&lt;EMPTY&gt;

### DebugAgent_GetProcessInfo_Response  {#DebugAgent_GetProcessInfo_Response data-text="DebugAgent_GetProcessInfo_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=295)*

&lt;EMPTY&gt;

### Filter  {#Filter data-text="Filter"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=144)*
<p>A filter that will apply to processes and components running now and in the
future. Any component or process that matches the given pattern and type
will be attached, thereafter allowing clients to query information about the
program(s). A valid filter will always contain a non-empty pattern string,
and a FilterType to discern what to compare the pattern against. Additional
options may be specified via FilterOptions.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Filter.pattern">
            <td><code>pattern</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A string pattern to be matched against the given |type|. An empty
pattern will result in a NO_PATTERN error.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Filter.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#FilterType'>FilterType</a></code>
            </td>
            <td><p>How to interpret |pattern|. See FilterType.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Filter.options">
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#FilterOptions'>FilterOptions</a></code>
            </td>
            <td><p>Additional options for this filter. See FilterOptions.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Launcher_Launch_Response  {#Launcher_Launch_Response data-text="Launcher_Launch_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=376)*

&lt;EMPTY&gt;

### MinidumpIterator_GetNext_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MinidumpIterator_GetNext_Response data-text="MinidumpIterator_GetNext_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=171)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="MinidumpIterator_GetNext_Response.minidump">
            <td><code>minidump</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ProcessInfo  {#ProcessInfo data-text="ProcessInfo"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=35)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ProcessInfo.process">
            <td><code>process</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ProcessInfo.moniker">
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ProcessInfo.thread">
            <td><code>thread</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>The koid of the thread that produced the information in |details|.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ProcessInfo.details">
            <td><code>details</code></td>
            <td>
                <code><a class='link' href='#ThreadDetails'>ThreadDetails</a></code>
            </td>
            <td><p>Details about the thread with |koid|, as specified in the
ThreadDetailsInterest given to |GetProcessInfo|.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ProcessInfoIterator_GetNext_Response  {#ProcessInfoIterator_GetNext_Response data-text="ProcessInfoIterator_GetNext_Response"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=88)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ProcessInfoIterator_GetNext_Response.info">
            <td><code>info</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProcessInfo'>ProcessInfo</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### DumpError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DumpError data-text="DumpError"}
Type: <code>uint32</code>

*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=223)*
<p>Error returned by |DebugAgent.Dump|.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DumpError.NOT_FOUND">
<td><h3 id="DumpError.NOT_FOUND" class="add-link hide-from-toc">NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>No running process or job matched |target|.</p>
</td>
        </tr>
        <tr id="DumpError.AMBIGUOUS_TARGET">
<td><h3 id="DumpError.AMBIGUOUS_TARGET" class="add-link hide-from-toc">AMBIGUOUS_TARGET</h3></td>
            <td><code>2</code></td>
            <td><p>|target.filter| matched more than one task.</p>
</td>
        </tr>
        <tr id="DumpError.INVALID_ARGS">
<td><h3 id="DumpError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>3</code></td>
            <td><p>|target| or |options| is empty or invalid.</p>
</td>
        </tr>
        <tr id="DumpError.BAD_HANDLE">
<td><h3 id="DumpError.BAD_HANDLE" class="add-link hide-from-toc">BAD_HANDLE</h3></td>
            <td><code>4</code></td>
            <td><p>The agent could not obtain or duplicate a kernel handle for the target.</p>
</td>
        </tr>
        <tr id="DumpError.BAD_STATE">
<td><h3 id="DumpError.BAD_STATE" class="add-link hide-from-toc">BAD_STATE</h3></td>
            <td><code>5</code></td>
            <td><p>The agent is not in a state to collect a dump.</p>
</td>
        </tr>
        <tr id="DumpError.NOT_SUPPORTED">
<td><h3 id="DumpError.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>6</code></td>
            <td><p>Dump collection is not supported by this agent.</p>
</td>
        </tr>
        <tr id="DumpError.INTERNAL_ERROR">
<td><h3 id="DumpError.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>7</code></td>
            <td><p>An internal error occurred while suspending, collecting, or streaming.</p>
</td>
        </tr>
</table>

### FilterError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FilterError data-text="FilterError"}
Type: <code>uint32</code>

*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=94)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FilterError.NO_PATTERN">
<td><h3 id="FilterError.NO_PATTERN" class="add-link hide-from-toc">NO_PATTERN</h3></td>
            <td><code>1</code></td>
            <td><p>Indicates that there was no pattern given in the filter.</p>
</td>
        </tr>
        <tr id="FilterError.UNKNOWN_TYPE">
<td><h3 id="FilterError.UNKNOWN_TYPE" class="add-link hide-from-toc">UNKNOWN_TYPE</h3></td>
            <td><code>2</code></td>
            <td><p>FilterType was either unspecified or an otherwise unknown type to this agent.</p>
</td>
        </tr>
        <tr id="FilterError.INVALID_OPTIONS">
<td><h3 id="FilterError.INVALID_OPTIONS" class="add-link hide-from-toc">INVALID_OPTIONS</h3></td>
            <td><code>3</code></td>
            <td><p>The set of options given in FilterOptions was not valid.</p>
</td>
        </tr>
</table>

### FilterType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FilterType data-text="FilterType"}
Type: <code>uint8</code>

*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=104)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FilterType.URL">
<td><h3 id="FilterType.URL" class="add-link hide-from-toc">URL</h3></td>
            <td><code>0</code></td>
            <td><p>Performs an exact match against a component's URL, sans hash values.
e.g. pattern fuchsia-pkg://fuchsia.com/package#meta/component.cm will
match fuchsia-pkg://fuchsia.com/package?hash=1234abcd#meta/component.cm.</p>
</td>
        </tr>
        <tr id="FilterType.MONIKER">
<td><h3 id="FilterType.MONIKER" class="add-link hide-from-toc">MONIKER</h3></td>
            <td><code>1</code></td>
            <td><p>Performs an exact match against a component's full moniker.</p>
</td>
        </tr>
        <tr id="FilterType.MONIKER_PREFIX">
<td><h3 id="FilterType.MONIKER_PREFIX" class="add-link hide-from-toc">MONIKER_PREFIX</h3></td>
            <td><code>2</code></td>
            <td><p>Matches any component moniker that includes the pattern as a prefix.</p>
</td>
        </tr>
        <tr id="FilterType.MONIKER_SUFFIX">
<td><h3 id="FilterType.MONIKER_SUFFIX" class="add-link hide-from-toc">MONIKER_SUFFIX</h3></td>
            <td><code>3</code></td>
            <td><p>Matches any component moniker that includes the pattern as a suffix.</p>
</td>
        </tr>
</table>

### MinidumpError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MinidumpError data-text="MinidumpError"}
Type: <code>uint32</code>

*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=157)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MinidumpError.NO_PROCESSES">
<td><h3 id="MinidumpError.NO_PROCESSES" class="add-link hide-from-toc">NO_PROCESSES</h3></td>
            <td><code>1</code></td>
            <td><p>No processes were yielded to the iterator. This could mean that the
supplied filter did not match any attached processes, or DebugAgent is
not attached to any processes.</p>
</td>
        </tr>
        <tr id="MinidumpError.INTERNAL_ERROR">
<td><h3 id="MinidumpError.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>2</code></td>
            <td><p>An error occurred while generating the minidump. These errors are opaque
to DebugAgent.</p>
</td>
        </tr>
</table>

### ProcessInfoError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ProcessInfoError data-text="ProcessInfoError"}
Type: <code>uint32</code>

*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=48)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ProcessInfoError.NO_PROCESSES">
<td><h3 id="ProcessInfoError.NO_PROCESSES" class="add-link hide-from-toc">NO_PROCESSES</h3></td>
            <td><code>1</code></td>
            <td><p>There were no attached processes to iterate over.</p>
</td>
        </tr>
        <tr id="ProcessInfoError.PROCESS_GONE">
<td><h3 id="ProcessInfoError.PROCESS_GONE" class="add-link hide-from-toc">PROCESS_GONE</h3></td>
            <td><code>2</code></td>
            <td><p>A process has died such that the iterator is invalid.</p>
</td>
        </tr>
        <tr id="ProcessInfoError.THREAD_GONE">
<td><h3 id="ProcessInfoError.THREAD_GONE" class="add-link hide-from-toc">THREAD_GONE</h3></td>
            <td><code>3</code></td>
            <td><p>A process's threads have been mutated such that the iterator is invalid.</p>
</td>
        </tr>
</table>


## **TABLES**

### DebugAgentOnFatalExceptionRequest  {#DebugAgentOnFatalExceptionRequest data-text="DebugAgentOnFatalExceptionRequest"}


*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=332)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugAgentOnFatalExceptionRequest.thread">
<td><h3 id="DebugAgentOnFatalExceptionRequest.thread" class="add-link hide-from-toc">1</h3></td>
            <td><code>thread</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>The faulting thread's koid.</p>
</td>
        </tr>
        <tr id="DebugAgentOnFatalExceptionRequest.backtrace">
<td><h3 id="DebugAgentOnFatalExceptionRequest.backtrace" class="add-link hide-from-toc">2</h3></td>
            <td><code>backtrace</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A stack trace from the faulting thread in symbolizer markup format.</p>
</td>
        </tr>
</table>

### DumpOptions  {#DumpOptions data-text="DumpOptions"}


*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=219)*
<p>Options controlling |DebugAgent.Dump| behavior. Reserved as an extensible
table for future dump options (such as pruning thresholds or format flags).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### FilterOptions  {#FilterOptions data-text="FilterOptions"}


*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=118)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FilterOptions.recursive">
<td><h3 id="FilterOptions.recursive" class="add-link hide-from-toc">1</h3></td>
            <td><code>recursive</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not to also match all child components in the matching
component's realm. When true, the matching component's full moniker will
be assumed to be the root of the realm, and all processes in all
children components launched in this realm will be attached to.</p>
</td>
        </tr>
        <tr id="FilterOptions.job_only">
<td><h3 id="FilterOptions.job_only" class="add-link hide-from-toc">2</h3></td>
            <td><code>job_only</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not to attach directly to the parent job of the process
matching the filter. When true, the parent job's non-exclusive debugger
exception channel (<code>ZX_EXCEPTION_CHANNEL_DEBUGGER</code>) is bound rather than
the exception channel of the process. This channel supports multiple
observers and delivers both process lifecycle events
(<code>ZX_EXCP_PROCESS_STARTING</code>, process name changes) and architectural and
policy exceptions.
See https://fuchsia.dev/fuchsia-src/concepts/kernel/exceptions#exception_channel_types
for more details.</p>
</td>
        </tr>
</table>

### GetProcessInfoOptions  {#GetProcessInfoOptions data-text="GetProcessInfoOptions"}


*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=185)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GetProcessInfoOptions.filter">
<td><h3 id="GetProcessInfoOptions.filter" class="add-link hide-from-toc">1</h3></td>
            <td><code>filter</code></td>
            <td>
                <code><a class='link' href='#Filter'>Filter</a></code>
            </td>
            <td><p>A filter that will reduce the number of processes that are iterated
over. This will not install any new filters and will not cause new
processes to be attached. Instead, this filter will be applied to
already attached processes, which can be useful if there are many
processes currently attached.</p>
</td>
        </tr>
        <tr id="GetProcessInfoOptions.interest">
<td><h3 id="GetProcessInfoOptions.interest" class="add-link hide-from-toc">2</h3></td>
            <td><code>interest</code></td>
            <td>
                <code><a class='link' href='#ThreadDetailsInterest'>ThreadDetailsInterest</a></code>
            </td>
            <td><p>Clients should specify the data they are interested in being yielded
from the iterator here. Any unspecified fields will be assumed to be
false. See ThreadDetailsInterest for descriptions of possible data.</p>
</td>
        </tr>
</table>

### LaunchOptions  {#LaunchOptions data-text="LaunchOptions"}


*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=354)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LaunchOptions.monitor_root_job">
<td><h3 id="LaunchOptions.monitor_root_job" class="add-link hide-from-toc">1</h3></td>
            <td><code>monitor_root_job</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the launched DebugAgent should bind to the root job's debugger
exception channel. Defaults to true when omitted.</p>
</td>
        </tr>
        <tr id="LaunchOptions.catch_root_job_exceptions">
<td><h3 id="LaunchOptions.catch_root_job_exceptions" class="add-link hide-from-toc">2</h3></td>
            <td><code>catch_root_job_exceptions</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the launched DebugAgent should also catch architectural and
policy exceptions on the root job's debugger exception channel during an
active debug_ipc session when |monitor_root_job| is true. Defaults to
false when omitted.</p>
</td>
        </tr>
</table>

### MinidumpOptions  {#MinidumpOptions data-text="MinidumpOptions"}


*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=177)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MinidumpOptions.filter">
<td><h3 id="MinidumpOptions.filter" class="add-link hide-from-toc">1</h3></td>
            <td><code>filter</code></td>
            <td>
                <code><a class='link' href='#Filter'>Filter</a></code>
            </td>
            <td><p>This will not install any new filters and will not cause new processes
to be attached. Rather, this filter will be applied to already attached
processes.</p>
</td>
        </tr>
</table>

### ThreadDetails  {#ThreadDetails data-text="ThreadDetails"}


*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=29)*
<p>Details about a particular thread. The fields will be included as per the
ThreadDetailsInterest supplied when creating the ProcessInfoIterator via
|GetProcessInfo|.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ThreadDetails.backtrace">
<td><h3 id="ThreadDetails.backtrace" class="add-link hide-from-toc">1</h3></td>
            <td><code>backtrace</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A stack trace from the current thread in symbolizer markup format.</p>
</td>
        </tr>
</table>

### ThreadDetailsInterest  {#ThreadDetailsInterest data-text="ThreadDetailsInterest"}


*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=18)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ThreadDetailsInterest.backtrace">
<td><h3 id="ThreadDetailsInterest.backtrace" class="add-link hide-from-toc">1</h3></td>
            <td><code>backtrace</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Produce a backtrace in symbolizer markup format for each thread.
If this is unspecified, no backtrace will be included in the
ThreadDetails yielded by ProcessInfoIterator.</p>
</td>
        </tr>
</table>


## **UNIONS**

### DebugAgent_AttachTo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DebugAgent_AttachTo_Result data-text="DebugAgent_AttachTo_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=277)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugAgent_AttachTo_Result.response">
<td><h3 id="DebugAgent_AttachTo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_AttachTo_Response'>DebugAgent_AttachTo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_AttachTo_Result.err">
<td><h3 id="DebugAgent_AttachTo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FilterError'>FilterError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_AttachTo_Result.framework_err">
<td><h3 id="DebugAgent_AttachTo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DebugAgent_Connect_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DebugAgent_Connect_Result data-text="DebugAgent_Connect_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=247)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugAgent_Connect_Result.response">
<td><h3 id="DebugAgent_Connect_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_Connect_Response'>DebugAgent_Connect_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_Connect_Result.err">
<td><h3 id="DebugAgent_Connect_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_Connect_Result.framework_err">
<td><h3 id="DebugAgent_Connect_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DebugAgent_Dump_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DebugAgent_Dump_Result data-text="DebugAgent_Dump_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=326)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugAgent_Dump_Result.response">
<td><h3 id="DebugAgent_Dump_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_Dump_Response'>DebugAgent_Dump_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_Dump_Result.err">
<td><h3 id="DebugAgent_Dump_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DumpError'>DumpError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_Dump_Result.framework_err">
<td><h3 id="DebugAgent_Dump_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DebugAgent_GetMinidumps_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DebugAgent_GetMinidumps_Result data-text="DebugAgent_GetMinidumps_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=304)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugAgent_GetMinidumps_Result.response">
<td><h3 id="DebugAgent_GetMinidumps_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_GetMinidumps_Response'>DebugAgent_GetMinidumps_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_GetMinidumps_Result.err">
<td><h3 id="DebugAgent_GetMinidumps_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FilterError'>FilterError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_GetMinidumps_Result.framework_err">
<td><h3 id="DebugAgent_GetMinidumps_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DebugAgent_GetProcessInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DebugAgent_GetProcessInfo_Result data-text="DebugAgent_GetProcessInfo_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=295)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugAgent_GetProcessInfo_Result.response">
<td><h3 id="DebugAgent_GetProcessInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DebugAgent_GetProcessInfo_Response'>DebugAgent_GetProcessInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_GetProcessInfo_Result.err">
<td><h3 id="DebugAgent_GetProcessInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FilterError'>FilterError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DebugAgent_GetProcessInfo_Result.framework_err">
<td><h3 id="DebugAgent_GetProcessInfo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DumpTarget [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DumpTarget data-text="DumpTarget"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=201)*
<p>Identifies the process or job to dump in |DebugAgent.Dump|.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DumpTarget.koid">
<td><h3 id="DumpTarget.koid" class="add-link hide-from-toc">1</h3></td>
            <td><code>koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>A process or job koid. A process koid produces a single ELF core
(<code>ET_CORE</code>), and a job koid produces a recursive job archive (<code>ar</code>).</p>
</td>
        </tr>
        <tr id="DumpTarget.filter">
<td><h3 id="DumpTarget.filter" class="add-link hide-from-toc">2</h3></td>
            <td><code>filter</code></td>
            <td>
                <code><a class='link' href='#Filter'>Filter</a></code>
            </td>
            <td><p>A component filter resolved once against currently running tasks without
installing a persistent filter. Resolves to a single job (producing a
job archive) when |options.job_only| is true, or a single process
(producing an <code>ET_CORE</code>) when |options.job_only| is false or unset.
Setting |options.recursive| expands the match across child components in
the matched realm; if more than one task matches, |Dump| fails with
|DumpError.AMBIGUOUS_TARGET|.</p>
</td>
        </tr>
</table>

### Launcher_Launch_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Launcher_Launch_Result data-text="Launcher_Launch_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=376)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Launcher_Launch_Result.response">
<td><h3 id="Launcher_Launch_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Launcher_Launch_Response'>Launcher_Launch_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Launcher_Launch_Result.err">
<td><h3 id="Launcher_Launch_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Launcher_Launch_Result.framework_err">
<td><h3 id="Launcher_Launch_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### MinidumpIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MinidumpIterator_GetNext_Result data-text="MinidumpIterator_GetNext_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=171)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="MinidumpIterator_GetNext_Result.response">
<td><h3 id="MinidumpIterator_GetNext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#MinidumpIterator_GetNext_Response'>MinidumpIterator_GetNext_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="MinidumpIterator_GetNext_Result.err">
<td><h3 id="MinidumpIterator_GetNext_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#MinidumpError'>MinidumpError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ProcessInfoIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProcessInfoIterator_GetNext_Result data-text="ProcessInfoIterator_GetNext_Result"}
*Defined in [fuchsia.debugger/debug_agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugger/debug_agent.fidl;l=88)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProcessInfoIterator_GetNext_Result.response">
<td><h3 id="ProcessInfoIterator_GetNext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProcessInfoIterator_GetNext_Response'>ProcessInfoIterator_GetNext_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProcessInfoIterator_GetNext_Result.err">
<td><h3 id="ProcessInfoIterator_GetNext_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ProcessInfoError'>ProcessInfoError</a></code>
            </td>
            <td></td>
        </tr>
</table>



