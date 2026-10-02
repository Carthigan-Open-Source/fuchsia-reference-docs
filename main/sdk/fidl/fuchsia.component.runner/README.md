<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.component.runner

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## ComponentController {#ComponentController}
*Defined in [fuchsia.component.runner/component_runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/component_runner.fidl;l=227)*
<p>A protocol for binding and controlling the lifetime of a component instance
started using <code>ComponentRunner.Start()</code>. The component manager is the
intended direct client of this protocol.</p>
<p>When the controlled component instance terminates or becomes inaccessible
for any reason, the server closes the connection with an epitaph.</p>
<h1>Lifecycle</h1>
<p>A component may exist in one of two states: <code>Started</code>, or <code>Stopped</code>. The
component is <code>Started</code> from the time <code>ComponentRunner.Start()</code> is called
until the ComponentRunner closes the ComponentController handle. The
component then transitions to <code>Stopped</code>.</p>
<p>Component manager uses ComponentController to terminate a component in two
steps:</p>
<ol>
<li>Component manager calls <code>Stop()</code> to indicate that the ComponentRunner
should stop a component's execution and send the <code>OnStop</code> event.</li>
<li>If after some time the ComponentController is not closed, component
manager calls <code>Kill()</code> to indicate that the ComponentRunner must halt a
component's execution immediately, and then send the <code>OnStop</code> event.
The component manager may wait some period of time after calling <code>Kill()</code>
before sending <code>OnStop</code>, but makes no guarantees it will wait or for how long.</li>
</ol>
<p>Component manager first waits for the ComponentController to close, and
then tears down the namespace it hosts for the stopped component. Component
manager may call <code>Kill()</code> without first having called <code>Stop()</code>.</p>
<p>Before stopping, a component can optionally use <code>OnEscrow</code> to store some
state in the framework, to receive those state again the next time it is
started.</p>
<p>When the component stops, the runner should send an <code>OnStop</code> event
instead of just closing the channel, to report the component's termination status
(see below) and (optionally) an exit code. Once the runner has sent <code>OnStop</code>
it is free to close [ComponentRunner]; the component framework will close
its end of the channel when it receives this event.</p>
<h2>Legacy</h2>
<p>Instead of sending <code>OnStop</code>, it is also legal for a runner to close the channel
with with an epitaph equal to the termination status, but this is a legacy method
for backward compatibility that's no longer recommended.</p>
<h1>Termination status</h1>
<p>The termination status indicates the component's final disposition in the eyes of
the runner.</p>
<p>Note that termination status is <em>not</em> synonymous with a component's exit code.
A component's exit code, which is optional for a runner to report, is an
integer that represents the program's own return code. For example, for ELF
components, it is the value returned by main(). The termination status is
the <em>runner</em>'s status code for the component's termination, which may capture
failure modes that occur in the context of the runner itself rather than the
program.</p>
<p>The following termination statuses may be sent by the server on error:</p>
<ul>
<li><code>ZX_OK</code>: The component exited successfully, typically because the
component was asked to stop or it decided independently to exit.</li>
<li><code>INVALID_ARGUMENTS</code>:
<ul>
<li><code>start_info.resolved_url</code> is not supported by this
runner;</li>
<li><code>start_info</code> contains missing or invalid arguments.</li>
</ul>
</li>
<li><code>INSTANCE_CANNOT_START</code>: The runner could not start the component.
For example, a critical part of the program could not be found or
loaded, or the referenced binary was invalid for this runner.</li>
<li><code>RESOURCE_UNAVAILABLE</code>: The component could not be launched due to
lack of resources.</li>
<li><code>INTERNAL</code>: An unexpected internal runner error was encountered.</li>
<li><code>INSTANCE_DIED</code>: The component instance was started but
subsequently terminated with an error.</li>
<li>Other status codes (e.g. <code>ZX_ERR_PEER_CLOSED</code>) may indicate a failure
of the component runner itself. The component manager may respond to such
failures by terminating the component runner's job to ensure system
stability.</li>
</ul>


### Kill {#ComponentController.Kill}

<p>Stop this component instance immediately.</p>
<p>The ComponentRunner must immediately kill the component instance, and
then close this connection with an epitaph. After the connection
closes, component manager considers this component instance to be
Stopped and the component's namespace will be torn down.</p>
<p>In some cases Kill() may be issued before Stop(), but that is not
guaranteed.</p>



#### Request {#ComponentController.Kill_Request}

&lt;EMPTY&gt;


### OnEscrow {#ComponentController.OnEscrow}

<p>Store some of the component's state in the framework, to be redelivered
to the component the next time it's started (a practice called
"escrowing").</p>
<p>When the framework receives this event, it will wait until the current
execution of the component has finished, then start the component again
when the <code>ZX_CHANNEL_READABLE</code> signal is observed on <code>outgoing_dir</code>.</p>
<p>Repeated calls will replace the old escrowed value. This is discouraged.</p>
<p>Handles escrowed via <code>OnEscrow</code> are always delivered to the next
execution of the component.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>




#### Response {#ComponentController.OnEscrow_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ComponentControllerOnEscrowRequest'>ComponentControllerOnEscrowRequest</a></code>
            </td>
        </tr>
</table>

### OnPublishDiagnostics {#ComponentController.OnPublishDiagnostics}

<p>Event for runners to publish diagnostics to the platform.</p>
<p>This event signals to the platform that the runner for this
component is publishing diagnostics about the runtime of the
component. The component manager may optionally expose this data
to clients.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>




#### Response {#ComponentController.OnPublishDiagnostics_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ComponentDiagnostics'>ComponentDiagnostics</a></code>
            </td>
        </tr>
</table>

### OnStop {#ComponentController.OnStop}

<p>Report that the component has stopped, with data about its termination. This will
cause the component to make a lifecycle transition to <code>Stopped</code>.</p>
<p>Once the runner has sent <code>OnStop</code> it is free to close this [ComponentRunner]; the
component framework will close its end of the channel when it receives this event.</p>
<p>Alternatively, a runner may close the controller channel without this event to signal
component stop, but this method is legacy and no longer recommended.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>




#### Response {#ComponentController.OnStop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ComponentStopInfo'>ComponentStopInfo</a></code>
            </td>
        </tr>
</table>

### Stop {#ComponentController.Stop}

<p>Request to stop the component instance.</p>
<p>After stopping the component instance, the server should close this
connection with an epitaph. After the connection
closes, component manager considers this component instance to be
Stopped and the component's namespace will be torn down.</p>



#### Request {#ComponentController.Stop_Request}

&lt;EMPTY&gt;


## ComponentRunner {#ComponentRunner}
*Defined in [fuchsia.component.runner/component_runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/component_runner.fidl;l=28)*
<p>A protocol used for running components.</p>
<p>This protocol is implemented by components which provide a runtime
environment for other components.</p>
<p>Note: The component manager is the only intended direct client of this
interface.</p>


### Start {#ComponentRunner.Start}

<p>Start running a component instance described by <code>start_info</code>.</p>
<p>Component manager binds and uses <code>controller</code> to control the
lifetime of the newly started component instance.</p>
<p>Errors are delivered as epitaphs over the <code>ComponentController</code>
protocol. In the event of an error, the runner must ensure that
resources are cleaned up.</p>



#### Request {#ComponentRunner.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>start_info</code></td>
            <td>
                <code><a class='link' href='#ComponentStartInfo'>ComponentStartInfo</a></code>
            </td>
        </tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#ComponentController'>ComponentController</a></code>
            </td>
        </tr>
</table>


## TaskProvider {#TaskProvider}
*Defined in [fuchsia.component.runner/task_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/task_provider.fidl;l=12)*
<p>Served by runners that want to make a zircon job available through their runtime directory.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetJob {#TaskProvider.GetJob}

<p>Returns a job handle for the component requested.</p>
<p>On success, returns a handle with the same rights as the runner's.</p>



#### Request {#TaskProvider.GetJob_Request}

&lt;EMPTY&gt;


#### Response {#TaskProvider.GetJob_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#TaskProvider_GetJob_Result'>TaskProvider_GetJob_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### TaskProvider_GetJob_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TaskProvider_GetJob_Response data-text="TaskProvider_GetJob_Response"}
*Defined in [fuchsia.component.runner/task_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/task_provider.fidl;l=16)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TaskProvider_GetJob_Response.job">
            <td><code>job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### ComponentControllerOnEscrowRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentControllerOnEscrowRequest data-text="ComponentControllerOnEscrowRequest"}


*Defined in [fuchsia.component.runner/component_runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/component_runner.fidl;l=276)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ComponentControllerOnEscrowRequest.outgoing_dir">
<td><h3 id="ComponentControllerOnEscrowRequest.outgoing_dir" class="add-link hide-from-toc">1</h3></td>
            <td><code>outgoing_dir</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>Escrow the outgoing directory server endpoint. Whenever the
component is started, the framework will return this channel via
<a class='link' href='#ComponentStartInfo.outgoing_dir'>ComponentStartInfo.outgoing_dir</a>.</p>
</td>
        </tr>
        <tr id="ComponentControllerOnEscrowRequest.escrowed_dictionary">
<td><h3 id="ComponentControllerOnEscrowRequest.escrowed_dictionary" class="add-link hide-from-toc">2</h3></td>
            <td><code>escrowed_dictionary</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.sandbox/'>fuchsia.component.sandbox</a>/<a class='link' href='../fuchsia.component.sandbox/#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td><p>Escrow some user defined state. Whenever the component is started,
the framework will return these handles via
<a class='link' href='#ComponentStartInfo.escrowed_dictionary'>ComponentStartInfo.escrowed_dictionary</a>.</p>
<p>The framework will not wait for any signals on these objects.</p>
<h2>Example</h2>
<p>Let's say a component needs to escrow an event pair that represents
the result of some expensive calculation. It can create a
dictionary, put the event pair inside with an appropriate key
(e.g. <code>"my_event_pair"</code>), then check for that entry on startup.
Note that this is deprecated, please use
<code>escrowed_dictionary_handle</code> instead.</p>
</td>
        </tr>
        <tr id="ComponentControllerOnEscrowRequest.escrowed_dictionary_handle">
<td><h3 id="ComponentControllerOnEscrowRequest.escrowed_dictionary_handle" class="add-link hide-from-toc">3</h3></td>
            <td><code>escrowed_dictionary_handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>Escrow some user defined state. Whenever the component is started,
the framework will return these handles via
<a class='link' href='#ComponentStartInfo.escrowed_dictionary'>ComponentStartInfo.escrowed_dictionary</a>.</p>
<p>The framework will not wait for any signals on these objects.</p>
<h2>Example</h2>
<p>Let's say a component needs to escrow an event pair that represents
the result of some expensive calculation. It can create a
dictionary, put the event pair inside with an appropriate key
(e.g. <code>"my_event_pair"</code>), then check for that entry on startup.</p>
</td>
        </tr>
        <tr id="ComponentControllerOnEscrowRequest.recoverable_bytes">
<td><h3 id="ComponentControllerOnEscrowRequest.recoverable_bytes" class="add-link hide-from-toc">4</h3></td>
            <td><code>recoverable_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Recoverable bytes when this component stops running. Used to track
how much memory is saved when a component is escrowed, which is only
used for development purposes.</p>
</td>
        </tr>
</table>

### ComponentDiagnostics [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentDiagnostics data-text="ComponentDiagnostics"}


*Defined in [fuchsia.component.runner/component_runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/component_runner.fidl;l=376)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ComponentDiagnostics.tasks">
<td><h3 id="ComponentDiagnostics.tasks" class="add-link hide-from-toc">1</h3></td>
            <td><code>tasks</code></td>
            <td>
                <code><a class='link' href='#ComponentTasks'>ComponentTasks</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ComponentNamespaceEntry [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentNamespaceEntry data-text="ComponentNamespaceEntry"}


*Defined in [fuchsia.component.runner/component_runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/component_runner.fidl;l=46)*
<p>A single component namespace entry, which describes a namespace mount point
(<code>path</code>) and the directory backing it (<code>directory</code>). This type is usually
composed inside a vector.  See <code>ComponentStartInfo.ns</code> for more details.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ComponentNamespaceEntry.path">
<td><h3 id="ComponentNamespaceEntry.path" class="add-link hide-from-toc">1</h3></td>
            <td><code>path</code></td>
            <td>
                <code>string:4095</code>
            </td>
            <td><p>The mount point for the directory, including a
leading slash. For example: "/pkg", "/svc", or "/config/data".</p>
</td>
        </tr>
        <tr id="ComponentNamespaceEntry.directory">
<td><h3 id="ComponentNamespaceEntry.directory" class="add-link hide-from-toc">2</h3></td>
            <td><code>directory</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>The directory mounted at the above <code>path</code>.</p>
</td>
        </tr>
</table>

### ComponentStartInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentStartInfo data-text="ComponentStartInfo"}


*Defined in [fuchsia.component.runner/component_runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/component_runner.fidl;l=56)*
<p>Parameters for starting a new component instance.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ComponentStartInfo.resolved_url">
<td><h3 id="ComponentStartInfo.resolved_url" class="add-link hide-from-toc">1</h3></td>
            <td><code>resolved_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>The URL of the component. Called <code>resolved_url</code> instead of just <code>url</code>
for historical reasons.</p>
</td>
        </tr>
        <tr id="ComponentStartInfo.program">
<td><h3 id="ComponentStartInfo.program" class="add-link hide-from-toc">2</h3></td>
            <td><code>program</code></td>
            <td>
                <code><a class='link' href='../fuchsia.data/'>fuchsia.data</a>/<a class='link' href='../fuchsia.data/#Dictionary'>Dictionary</a></code>
            </td>
            <td><p>The component's program declaration.
This information originates from <code>ComponentDecl.program</code>.</p>
</td>
        </tr>
        <tr id="ComponentStartInfo.ns">
<td><h3 id="ComponentStartInfo.ns" class="add-link hide-from-toc">3</h3></td>
            <td><code>ns</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ComponentNamespaceEntry'>ComponentNamespaceEntry</a>&gt;:32</code>
            </td>
            <td><p>The namespace to provide to the component instance.</p>
<p>A namespace specifies the set of directories that a component instance
receives at start-up. Through the namespace directories, a component
may access capabilities available to it. The contents of the namespace
are mainly determined by the component's <code>use</code> declarations but may
also contain additional capabilities automatically provided by the
framework.</p>
<p>By convention, a component's namespace typically contains some or all
of the following directories:</p>
<ul>
<li>"/svc": A directory containing services that the component requested
to use via its "import" declarations.</li>
<li>"/pkg": A directory containing the component's package, including its
binaries, libraries, and other assets.</li>
</ul>
<p>The mount points specified in each entry must be unique and
non-overlapping. For example, [{"/foo", ..}, {"/foo/bar", ..}] is
invalid.</p>
</td>
        </tr>
        <tr id="ComponentStartInfo.outgoing_dir">
<td><h3 id="ComponentStartInfo.outgoing_dir" class="add-link hide-from-toc">4</h3></td>
            <td><code>outgoing_dir</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>The directory this component serves.</p>
</td>
        </tr>
        <tr id="ComponentStartInfo.runtime_dir">
<td><h3 id="ComponentStartInfo.runtime_dir" class="add-link hide-from-toc">5</h3></td>
            <td><code>runtime_dir</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>The directory served by the runner to present runtime information about
the component. The runner must either serve it, or drop it to avoid
blocking any consumers indefinitely.</p>
</td>
        </tr>
        <tr id="ComponentStartInfo.numbered_handles">
<td><h3 id="ComponentStartInfo.numbered_handles" class="add-link hide-from-toc">6</h3></td>
            <td><code>numbered_handles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.process/'>fuchsia.process</a>/<a class='link' href='../fuchsia.process/#HandleInfo'>HandleInfo</a>&gt;:128</code>
            </td>
            <td><p>The numbered handles that were passed to the component.</p>
<p>If the component does not support numbered handles, the runner is expected
to close the handles.</p>
</td>
        </tr>
        <tr id="ComponentStartInfo.encoded_config">
<td><h3 id="ComponentStartInfo.encoded_config" class="add-link hide-from-toc">7</h3></td>
            <td><code>encoded_config</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Data'>Data</a></code>
            </td>
            <td><p>Binary representation of the component's configuration.</p>
<h1>Layout</h1>
<p>The first 2 bytes of the data should be interpreted as an unsigned 16-bit
little-endian integer which denotes the number of bytes following it that
contain the configuration checksum. After the checksum, all the remaining
bytes are a persistent FIDL message of a top-level struct. The struct's
fields match the configuration fields of the component's compiled manifest
in the same order.</p>
</td>
        </tr>
        <tr id="ComponentStartInfo.break_on_start">
<td><h3 id="ComponentStartInfo.break_on_start" class="add-link hide-from-toc">8</h3></td>
            <td><code>break_on_start</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>An eventpair that debuggers can use to defer the launch of the component.</p>
<p>For example, ELF runners hold off from creating processes in the component
until ZX_EVENTPAIR_PEER_CLOSED is signaled on this eventpair. They also
ensure that runtime_dir is served before waiting on this eventpair.
ELF debuggers can query the runtime_dir to decide whether to attach before
they drop the other side of the eventpair, which is sent in the payload of
the DebugStarted event in fuchsia.component.events.</p>
</td>
        </tr>
        <tr id="ComponentStartInfo.component_instance">
<td><h3 id="ComponentStartInfo.component_instance" class="add-link hide-from-toc">9</h3></td>
            <td><code>component_instance</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>An opaque token that represents the component instance.</p>
<p>The <code>fuchsia.component/Introspector</code> protocol may be used to get the
string moniker of the instance from this token.</p>
<p>Runners may publish this token as part of diagnostics information, to
identify the running component without knowing its moniker.</p>
<p>The token is invalidated when the component instance is destroyed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="ComponentStartInfo.escrowed_dictionary">
<td><h3 id="ComponentStartInfo.escrowed_dictionary" class="add-link hide-from-toc">10</h3></td>
            <td><code>escrowed_dictionary</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.sandbox/'>fuchsia.component.sandbox</a>/<a class='link' href='../fuchsia.component.sandbox/#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td><p>A dictionary containing data and handles that the component has escrowed
during its previous execution via <a class='link' href='#ComponentController.OnEscrow'>ComponentController.OnEscrow</a>. Note
that this field is considered deprecated, please use
<code>escrowed_dictionary_handle</code> instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="ComponentStartInfo.escrowed_dictionary_handle">
<td><h3 id="ComponentStartInfo.escrowed_dictionary_handle" class="add-link hide-from-toc">11</h3></td>
            <td><code>escrowed_dictionary_handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>A dictionary containing data and handles that the component has escrowed
during its previous execution via <a class='link' href='#ComponentController.OnEscrow'>ComponentController.OnEscrow</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### ComponentStopInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentStopInfo data-text="ComponentStopInfo"}


*Defined in [fuchsia.component.runner/component_runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/component_runner.fidl;l=328)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ComponentStopInfo.termination_status">
<td><h3 id="ComponentStopInfo.termination_status" class="add-link hide-from-toc">1</h3></td>
            <td><code>termination_status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
            <td><p>The component's termination status, as documented on [ComponentRunner] above.</p>
<p>The caller should set this field. If it is absent, the framework will assume
a value of ZX_OK.</p>
</td>
        </tr>
        <tr id="ComponentStopInfo.exit_code">
<td><h3 id="ComponentStopInfo.exit_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>exit_code</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>(Optional) The exit code of the component instance.</p>
<p>Runner implementors may map their runtime specific exit code concept
(such as libc exit status) to this field. Or they may choose to
leave this blank.</p>
</td>
        </tr>
</table>

### ComponentTasks [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentTasks data-text="ComponentTasks"}


*Defined in [fuchsia.component.runner/component_runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/component_runner.fidl;l=356)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ComponentTasks.component_task">
<td><h3 id="ComponentTasks.component_task" class="add-link hide-from-toc">1</h3></td>
            <td><code>component_task</code></td>
            <td>
                <code><a class='link' href='#Task'>Task</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ComponentTasks.parent_task">
<td><h3 id="ComponentTasks.parent_task" class="add-link hide-from-toc">2</h3></td>
            <td><code>parent_task</code></td>
            <td>
                <code><a class='link' href='#Task'>Task</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### Task [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Task data-text="Task"}
*Defined in [fuchsia.component.runner/component_runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/component_runner.fidl;l=346)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Task.job">
<td><h3 id="Task.job" class="add-link hide-from-toc">1</h3></td>
            <td><code>job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Task.process">
<td><h3 id="Task.process" class="add-link hide-from-toc">2</h3></td>
            <td><code>process</code></td>
            <td>
                <code>handle&lt;process&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Task.thread">
<td><h3 id="Task.thread" class="add-link hide-from-toc">3</h3></td>
            <td><code>thread</code></td>
            <td>
                <code>handle&lt;thread&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### TaskProvider_GetJob_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TaskProvider_GetJob_Result data-text="TaskProvider_GetJob_Result"}
*Defined in [fuchsia.component.runner/task_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/task_provider.fidl;l=16)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TaskProvider_GetJob_Result.response">
<td><h3 id="TaskProvider_GetJob_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TaskProvider_GetJob_Response'>TaskProvider_GetJob_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TaskProvider_GetJob_Result.err">
<td><h3 id="TaskProvider_GetJob_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_HANDLE_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/component_runner.fidl;l=18">MAX_HANDLE_COUNT</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_NAMESPACE_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runner/component_runner.fidl;l=17">MAX_NAMESPACE_COUNT</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>
