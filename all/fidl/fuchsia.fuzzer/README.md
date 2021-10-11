<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.fuzzer



## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.fuzzer/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/controller.fidl;l=72)*

<p>Provides the management interface for fuzzing.</p>
<p>Within the component test framework, the fuzz_test_runner creates the underlying channel for
this protocol, passing one end to the fuzzer being started and the other to the fuzz_manager.</p>
<p>The channel is closed when the fuzzer is no longer needed, and on error. Clients should exit and
not attempt to reconnect.</p>


### AddMonitor {#Controller.AddMonitor}



#### Request {#Controller.AddMonitor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>monitor</code></td>
            <td>
                <code><a class='link' href='#Monitor'>Monitor</a></code>
            </td>
        </tr></table>


#### Response {#Controller.AddMonitor_Response}
&lt;EMPTY&gt;

### AddToCorpus {#Controller.AddToCorpus}

<p>Writes the provided |input| to either the &quot;seed&quot; or &quot;live&quot; |corpus|.
Returns an error if transferring the input fails; see |Input| for details.</p>


#### Request {#Controller.AddToCorpus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>corpus</code></td>
            <td>
                <code><a class='link' href='#Corpus'>Corpus</a></code>
            </td>
        </tr><tr>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#Input'>Input</a></code>
            </td>
        </tr></table>


#### Response {#Controller.AddToCorpus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Cleanse {#Controller.Cleanse}

<p>Attempts to replace bytes of the given |test_input| with &quot;filler&quot; bytes, e.g. \x00, \xFF,
without changing the error produced.</p>
<p>Returns ZX_ERR_INVALID_ARGS if the provided |test_input| does not cause an error.
Returns an error if taking an input fails; see |Input| for details.</p>


#### Request {#Controller.Cleanse_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_input</code></td>
            <td>
                <code><a class='link' href='#Input'>Input</a></code>
            </td>
        </tr></table>


#### Response {#Controller.Cleanse_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_Cleanse_Result'>Controller_Cleanse_Result</a></code>
            </td>
        </tr></table>

### Configure {#Controller.Configure}

<p>See |Options|. Sets various execution and error detection parameters. This may be called
multiple times; only the most recently received options are used. If the |Options| parameter
omits one or more fields, those parameters are unchanged in the fuzzer. Until the initial
call to this method, the fuzzer should assume the default values for |Options|.</p>
<p>Returns ZX_OK if the options were set.
Returns ZX_ERR_BAD_STATE if a long-running call such as.Execute, Cleanse, Minimize, Fuzz, or
Merge is in progress.</p>


#### Request {#Controller.Configure_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#Options'>Options</a></code>
            </td>
        </tr></table>


#### Response {#Controller.Configure_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Execute {#Controller.Execute}

<p>Returns the result of running the target with a single |test_input|.
Returns an error if transferring the input fails; see |Input| for details.</p>


#### Request {#Controller.Execute_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_input</code></td>
            <td>
                <code><a class='link' href='#Input'>Input</a></code>
            </td>
        </tr></table>


#### Response {#Controller.Execute_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_Execute_Result'>Controller_Execute_Result</a></code>
            </td>
        </tr></table>

### Fuzz {#Controller.Fuzz}

<p>Runs the normal fuzzing feedback loop:</p>
<ol>
<li>Selects an input from the corpus.</li>
<li>Mutates the input.</li>
<li>Uses the |Adapter| to execute the input.</li>
<li>Checks feedback from |ProcessProxies|.</li>
<li>If the input produced useful feedback, adds it to the corpus.</li>
</ol>
<p>This loop continues until one of three conditions is met:</p>
<ol>
<li>The configured, non-zero number of |runs| has been reached.</li>
<li>The configured, non-zero |duration| elapses.</li>
<li>An error is detected, and returned.</li>
</ol>
<p>This is a long running call that continues executing after the method returns. Callers can
use |AddMonitor| to monitor the status of the call, and |GetResults| to retrieve the results
when it completes.</p>
<p>Returns ZX_ERR_BAD_STATE if another long-running call is in progress.</p>


#### Request {#Controller.Fuzz_Request}
&lt;EMPTY&gt;


#### Response {#Controller.Fuzz_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_Fuzz_Result'>Controller_Fuzz_Result</a></code>
            </td>
        </tr></table>

### GetOptions {#Controller.GetOptions}

<p>See |Options|. Gets the current values for the various execution and error detection
parameters.</p>


#### Request {#Controller.GetOptions_Request}
&lt;EMPTY&gt;


#### Response {#Controller.GetOptions_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#Options'>Options</a></code>
            </td>
        </tr></table>

### GetResults {#Controller.GetResults}

<p>Returns the result and the triggering input, if it exists, from the last fuzzing session.</p>


#### Request {#Controller.GetResults_Request}
&lt;EMPTY&gt;


#### Response {#Controller.GetResults_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Result'>Result</a></code>
            </td>
        </tr><tr>
            <td><code>error_input</code></td>
            <td>
                <code><a class='link' href='#Input'>Input</a></code>
            </td>
        </tr></table>

### GetStatus {#Controller.GetStatus}

<p>See |Status|. Returns various fuzzing metrics, e.g. total coverage, speed, etc.</p>


#### Request {#Controller.GetStatus_Request}
&lt;EMPTY&gt;


#### Response {#Controller.GetStatus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### Merge {#Controller.Merge}

<p>Attempts to shrink the corpora. Inputs from the seed corpus will be preserved. All other
inputs will be sorted by amount of feedback produced and input size, and only those inputs
that add new feedback not seen earlier in the sequence will be kept.</p>
<p>This is a long running call that continues executing after the method returns. Callers can
use |AddMonitor| to monitor the status of the call, and |GetCorpusReader| to retrieve the
results when it completes.</p>
<p>Returns ZX_ERR_BAD_STATE if another long-running call is in progress.
Returns ZX_ERR_INVALID_ARGS if an input in the seed corpus causes an error. Skips inputs in
the live corpus that cause errors.</p>


#### Request {#Controller.Merge_Request}
&lt;EMPTY&gt;


#### Response {#Controller.Merge_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Minimize {#Controller.Minimize}

<p>Attempts to find the smallest input that produces the same error as the given |test_input|,
constrained by the configured |total_time| and/or |runs| options.</p>
<p>This is a long running call that continues executing after the method returns. Callers can
use |AddMonitor| to monitor the status of the call, and |GetResults| to retrieve the results
when it completes.</p>
<p>Returns ZX_ERR_BAD_STATE if another long-running call is in progress.
Returns ZX_ERR_INVALID_ARGS if the provided |test_input| does not cause an error.
Returns an error if taking an input fails; see |Input| for details.</p>


#### Request {#Controller.Minimize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_input</code></td>
            <td>
                <code><a class='link' href='#Input'>Input</a></code>
            </td>
        </tr></table>


#### Response {#Controller.Minimize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_Minimize_Result'>Controller_Minimize_Result</a></code>
            </td>
        </tr></table>

### ReadCorpus {#Controller.ReadCorpus}

<p>Returns a connected |corpus_reader| for either the &quot;seed&quot; or &quot;live&quot; corpus.</p>


#### Request {#Controller.ReadCorpus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>corpus</code></td>
            <td>
                <code><a class='link' href='#Corpus'>Corpus</a></code>
            </td>
        </tr><tr>
            <td><code>corpus_reader</code></td>
            <td>
                <code><a class='link' href='#CorpusReader'>CorpusReader</a></code>
            </td>
        </tr></table>


#### Response {#Controller.ReadCorpus_Response}
&lt;EMPTY&gt;

### ReadDictionary {#Controller.ReadDictionary}

<p>Returns the current dictionary as an Input, which may be empty.</p>


#### Request {#Controller.ReadDictionary_Request}
&lt;EMPTY&gt;


#### Response {#Controller.ReadDictionary_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='#Input'>Input</a></code>
            </td>
        </tr></table>

### WriteDictionary {#Controller.WriteDictionary}

<p>Parses and loads an AFL-style dictionary. Invalid entries are logged and skipped.
See also:
https://github.com/mirrorer/afl/blob/master/dictionaries/README.dictionaries</p>
<p>Returns an error if transferring the input fails; see |Input| for details.
Returns ZX_ERR_INVALID_ARGS if parsing the dictionary fails.</p>


#### Request {#Controller.WriteDictionary_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='#Input'>Input</a></code>
            </td>
        </tr></table>


#### Response {#Controller.WriteDictionary_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## ControllerProvider {#ControllerProvider}
*Defined in [fuchsia.fuzzer/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/controller.fidl;l=51)*

<p>Provides a |Controller| implementation.</p>
<p>This protocol is implemented by the fuzzer. This capability is <em>not</em> routed. Instead, the fuzzer
uses the channel provided by the fuzz-test-runner to send a client end of this interface to the
fuzz-registry via |Registry|.</p>


### Connect {#ControllerProvider.Connect}

<p>Connects a client to the fuzzer.</p>
<p>Within the component fuzzing framework, the fuzz-manager forawrds |Controller| connection
requests to the fuzz-registry, which uses clients of this interface provided by the fuzzers
themselves to perform the connection.</p>
<p>The fuzz-registry will close the channel on error, on a request to stop the fuzzer, or when
on its own exit. The fuzzer should exit and not attempt to reconnect when on channel close.</p>


#### Request {#ControllerProvider.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Controller'>Controller</a>&gt;</code>
            </td>
        </tr></table>



## CorpusReader {#CorpusReader}
*Defined in [fuchsia.fuzzer/corpus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/corpus.fidl;l=22)*

<p>Receives a sequence of test inputs belonging to a fuzzer's corpus.
Returns an error if the transfer fails.</p>


### Next {#CorpusReader.Next}



#### Request {#CorpusReader.Next_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_input</code></td>
            <td>
                <code><a class='link' href='#Input'>Input</a></code>
            </td>
        </tr></table>


#### Response {#CorpusReader.Next_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Monitor {#Monitor}
*Defined in [fuchsia.fuzzer/status.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/status.fidl;l=96)*

<p>See |Status|. This protocol is used to push status from the |Controller| to callers.</p>


### Update {#Monitor.Update}

<p>Sends the current status.</p>


#### Request {#Monitor.Update_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reason</code></td>
            <td>
                <code><a class='link' href='#UpdateReason'>UpdateReason</a></code>
            </td>
        </tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>


#### Response {#Monitor.Update_Response}
&lt;EMPTY&gt;

## ProcessProxy {#ProcessProxy}
*Defined in [fuchsia.fuzzer/process.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/process.fidl;l=32)*

<p>Coordinates feedback collection and other diagnostics with an instrumented, remote process under
test. The connection to the |ProcessProxy| should be established very early in a remote
process's lifecycle.</p>
<p>The channel is closed on FIDL error. Clients should exit and not attempt to reconnect.</p>


### AddFeedback {#ProcessProxy.AddFeedback}

<p>Adds a source of feedback from a remote process for use in guiding fuzzing.</p>
<p>The channel is closed on FIDL error. Clients should not attempt to reconnect.</p>


#### Request {#ProcessProxy.AddFeedback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>feedback</code></td>
            <td>
                <code><a class='link' href='#Feedback'>Feedback</a></code>
            </td>
        </tr></table>


#### Response {#ProcessProxy.AddFeedback_Response}
&lt;EMPTY&gt;

### Connect {#ProcessProxy.Connect}

<p>Registers the remote process with the fuzzing engine.</p>
<p>This method is called once per connection to set up the eventpair used by the proxy and
remote process to signal each other, and to provide the process proxy with the handle used
for querying status and debugging on error. It returns the options currently set in the
engine; see |Configure|.</p>
<p>The channel is closed on FIDL error. Clients should not attempt to reconnect.</p>


#### Request {#ProcessProxy.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>eventpair</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr><tr>
            <td><code>process</code></td>
            <td>
                <code>handle&lt;process&gt;</code>
            </td>
        </tr></table>


#### Response {#ProcessProxy.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#Options'>Options</a></code>
            </td>
        </tr></table>

## Registry {#Registry}
*Defined in [fuchsia.fuzzer/registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/registry.fidl;l=14)*

<p>Entry point for the fuzz_test_runner. It uses this protocol to transfer one end of a channel it
creates to the fuzz_manager. The other end is passed as a startup handle to the fuzzer component
itself, which provides |Controller|s on request.</p>


### Connect {#Registry.Connect}

<p>Connects the |Controller| to a registered fuzzer at |fuzzer_url|.</p>
<p>Uses a |ControllerProvider| that has been |Register|ed at the given |fuzzer_url| to connect
the given |controller|. If the associated provider is not available, it assumes it is
starting and blocks until the fuzzer calls |Register|, or the |timeout| elapses.
At most one call to |Connect| will block in this manner at a time.</p>
<p>Returns ZX_ERR_TIMED_OUT if |timeout| elapses without the provider becoming available.
Returns ZX_ERR_SHOULD_WAIT if already waiting for a fuzzer to start.</p>


#### Request {#Registry.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fuzzer_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Controller'>Controller</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>


#### Response {#Registry.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Register {#Registry.Register}

<p>Adds a |ControllerProvider|. This should be called by the fuzzer itself, using the channel
provided by the fuzz-test-runner, and in response to being started by the fuzz-manager. This
call will block until the fuzz-manager calls |GetProvider| and supplies the URL to associate
this fuzzer with.</p>
<p>The registry will close the channel to the fuzzer on error, on a corresponding call to
|ClearProvider|, or on exit. The fuzzer should exit when the channel closes.</p>


#### Request {#Registry.Register_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>provider</code></td>
            <td>
                <code><a class='link' href='#ControllerProvider'>ControllerProvider</a></code>
            </td>
        </tr></table>



### Unregister {#Registry.Unregister}

<p>Removes the provider associated with the given URL.</p>
<p>Return ZX_ERR_NOT_FOUND if no such provider exists in the registry.</p>


#### Request {#Registry.Unregister_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fuzzer_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr></table>


#### Response {#Registry.Unregister_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## TargetAdapter {#TargetAdapter}
*Defined in [fuchsia.fuzzer/adapter.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/adapter.fidl;l=17)*

<p>Maps test inputs to specific behaviors in the target code, e.g. by invoking APIs, making FIDL
calls. etc. The adapter includes the target-specific code often referred to as the &quot;fuzz target
function&quot;.</p>
<p>See also:
https://llvm.org/docs/LibFuzzer.html#fuzz-target</p>


### Connect {#TargetAdapter.Connect}

<p>Provides the eventpair used by driver and adapter to signal each other, and the shared VMO
used to provide test inputs to the adapter.</p>


#### Request {#TargetAdapter.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>eventpair</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr><tr>
            <td><code>test_input</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#TargetAdapter.Connect_Response}
&lt;EMPTY&gt;



## **STRUCTS**

### Controller_Cleanse_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_Cleanse_Response data-text="Controller_Cleanse_Response"}
*Defined in [fuchsia.fuzzer/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/controller.fidl;l=172)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_Cleanse_Response.cleansed">
            <td><code>cleansed</code></td>
            <td>
                <code><a class='link' href='#Input'>Input</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_Execute_Response  {#Controller_Execute_Response data-text="Controller_Execute_Response"}
*Defined in [fuchsia.fuzzer/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/controller.fidl;l=145)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_Execute_Response.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Result'>Result</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_Fuzz_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_Fuzz_Response data-text="Controller_Fuzz_Response"}
*Defined in [fuchsia.fuzzer/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/controller.fidl;l=193)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_Fuzz_Response.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Result'>Result</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Controller_Fuzz_Response.error_input">
            <td><code>error_input</code></td>
            <td>
                <code><a class='link' href='#Input'>Input</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_Minimize_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_Minimize_Response data-text="Controller_Minimize_Response"}
*Defined in [fuchsia.fuzzer/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/controller.fidl;l=161)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_Minimize_Response.minimized">
            <td><code>minimized</code></td>
            <td>
                <code><a class='link' href='#Input'>Input</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Input [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Input data-text="Input"}
*Defined in [fuchsia.fuzzer/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/controller.fidl;l=11)*

<p>Encapsulates transferring a fuzzer inputs over a socket, e.g. between a host and device via
overnet.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Input.socket">
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Socket that can be used to read the data.</p>

</td>
            <td>No default</td>
        </tr><tr id="Input.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The total amount of data to be transferred.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ProcessStats  {#ProcessStats data-text="ProcessStats"}
*Defined in [fuchsia.fuzzer/status.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/status.fidl;l=14)*

<p>Details about an instrumented process.</p>
<p>See also:
https://fuchsia.dev/fuchsia-src/reference/syscalls/object_get_info#zx_info_task_stats
https://fuchsia.dev/fuchsia-src/reference/syscalls/object_get_info#zx_info_task_runtime</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProcessStats.koid">
            <td><code>koid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The kernel object identifier of the task.</p>

</td>
            <td>No default</td>
        </tr><tr id="ProcessStats.mem_mapped_bytes">
            <td><code>mem_mapped_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The total size of mapped memory ranges in this process.</p>

</td>
            <td>No default</td>
        </tr><tr id="ProcessStats.mem_private_bytes">
            <td><code>mem_private_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Committed memory that is only mapped into this process.</p>

</td>
            <td>No default</td>
        </tr><tr id="ProcessStats.mem_shared_bytes">
            <td><code>mem_shared_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Committed memory that is mapped into this and at least one other process.</p>

</td>
            <td>No default</td>
        </tr><tr id="ProcessStats.mem_scaled_shared_bytes">
            <td><code>mem_scaled_shared_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Estimate of how much of |mem_shared_bytes| that this process owns.</p>

</td>
            <td>No default</td>
        </tr><tr id="ProcessStats.cpu_time">
            <td><code>cpu_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The total amount of time this process was running on a CPU and not blocked.</p>

</td>
            <td>No default</td>
        </tr><tr id="ProcessStats.queue_time">
            <td><code>queue_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ProcessStats.page_fault_time">
            <td><code>page_fault_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ProcessStats.lock_contention_time">
            <td><code>lock_contention_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Corpus [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Corpus}
Type: <code>uint8</code>

*Defined in [fuchsia.fuzzer/corpus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/corpus.fidl;l=10)*

<p>See |Controller.GetCorpusWriter| and |Controller.GetCorpusReader|.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Corpus.SEED">
            <td><code>SEED</code></td>
            <td><code>1</code></td>
            <td><p>Indicates a set of fixed, immutable inputs typically provided at start-up. These inputs are
never discarded when merging.</p>

</td>
        </tr><tr id="Corpus.LIVE">
            <td><code>LIVE</code></td>
            <td><code>2</code></td>
            <td><p>Indicates a set of inputs generated by the fuzzer. These may be modified and/or discarded
when merging and minimizing the corpus.</p>

</td>
        </tr></table>

### Result [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Result}
Type: <code>uint32</code>

*Defined in [fuchsia.fuzzer/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/controller.fidl;l=20)*

<p>See |Controller.Execute| and |Controller.Fuzz|.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Result.NO_ERRORS">
            <td><code>NO_ERRORS</code></td>
            <td><code>1</code></td>
            <td><p>No errors encountered.</p>

</td>
        </tr><tr id="Result.BAD_MALLOC">
            <td><code>BAD_MALLOC</code></td>
            <td><code>2</code></td>
            <td><p>A single memory allocation by an instrumented remote process exceeded the configured limit.</p>

</td>
        </tr><tr id="Result.CRASH">
            <td><code>CRASH</code></td>
            <td><code>3</code></td>
            <td><p>An instrumented process raised an exception.</p>

</td>
        </tr><tr id="Result.DEATH">
            <td><code>DEATH</code></td>
            <td><code>4</code></td>
            <td><p>A sanitizer runtime in an instrumented process detected an error.</p>

</td>
        </tr><tr id="Result.EXIT">
            <td><code>EXIT</code></td>
            <td><code>5</code></td>
            <td><p>An instrumented process exited unexpectedly.</p>

</td>
        </tr><tr id="Result.LEAK">
            <td><code>LEAK</code></td>
            <td><code>6</code></td>
            <td><p>A memory leak was detected in an instrumented process.</p>

</td>
        </tr><tr id="Result.OOM">
            <td><code>OOM</code></td>
            <td><code>7</code></td>
            <td><p>An instrumented process's memory usage exceeded the configured limit.</p>

</td>
        </tr><tr id="Result.TIMEOUT">
            <td><code>TIMEOUT</code></td>
            <td><code>8</code></td>
            <td><p>A single run exceeded the configured limit.</p>

</td>
        </tr></table>

### UpdateReason [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#UpdateReason}
Type: <code>uint8</code>

*Defined in [fuchsia.fuzzer/status.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/status.fidl;l=44)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UpdateReason.MISC">
            <td><code>MISC</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="UpdateReason.INIT">
            <td><code>INIT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="UpdateReason.NEW">
            <td><code>NEW</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="UpdateReason.PULSE">
            <td><code>PULSE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="UpdateReason.REDUCE">
            <td><code>REDUCE</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="UpdateReason.DONE">
            <td><code>DONE</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### Feedback [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Feedback data-text="Feedback"}


*Defined in [fuchsia.fuzzer/process.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/process.fidl;l=14)*

<p>Represents data collected from the fuzzer target as a result of executing a test input.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Feedback.id">
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#Identifier'>Identifier</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Feedback.inline_8bit_counters">
            <td>2</td>
            <td><code>inline_8bit_counters</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td><p>The provided VMOs contain inline 8-bit code-coverage edge counters for an LLVM module.
See also:
https://clang.llvm.org/docs/SanitizerCoverage.html#inline-8bit-counters</p>

</td>
        </tr></table>

### Options  {#Options data-text="Options"}


*Defined in [fuchsia.fuzzer/options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/options.fidl;l=10)*

<p>See |Controller.Configure|.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Options.runs">
            <td>1</td>
            <td><code>runs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Perform this many fuzzing runs, then exit normally. If unset (or zero), fuzz indefinitely.</p>

</td>
        </tr><tr id="Options.max_total_time">
            <td>2</td>
            <td><code>max_total_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>If non-zero, fuzz for this duration and then exit normally. If zero, fuzz indefinitely.
Defaults to 0.</p>

</td>
        </tr><tr id="Options.seed">
            <td>3</td>
            <td><code>seed</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="Options.max_input_size">
            <td>4</td>
            <td><code>max_input_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>If non-zero, limit the maximum size of a test input to this size, in bytes. Use 0 to disable
the limit. Defaults to 1 MB.</p>

</td>
        </tr><tr id="Options.mutation_depth">
            <td>5</td>
            <td><code>mutation_depth</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
        </tr><tr id="Options.dictionary_level">
            <td>6</td>
            <td><code>dictionary_level</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>If an AFL-style dictionary is supplied using |Controller.WriteDictionary|, include words up
to this level. Defaults to 0, i.e. words without an explicit level.</p>

</td>
        </tr><tr id="Options.detect_exits">
            <td>7</td>
            <td><code>detect_exits</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, treat instrumented process exits as fuzzing errors. Defaults to false.</p>

</td>
        </tr><tr id="Options.detect_leaks">
            <td>8</td>
            <td><code>detect_leaks</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, and ASan or LSan are available, try to detect memory leaks. Defaults to false.
Leak detection can be expensive, so it is recommended to first develop a corpus that covers
a reasonable amount of the code under test before attempting to detect leaks.</p>

</td>
        </tr><tr id="Options.run_limit">
            <td>9</td>
            <td><code>run_limit</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>If non-zero, any run that takes longer than this duration will raise a TIMEOUT error.
Use 0 to disable the limit. Defaults to 20 minutes.</p>

</td>
        </tr><tr id="Options.malloc_limit">
            <td>10</td>
            <td><code>malloc_limit</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>If non-zero, any allocation over this size in bytes will raise a BAD_MALLOC error. Use 0 to
disable the limit. Defaults to 2 GB.</p>

</td>
        </tr><tr id="Options.oom_limit">
            <td>11</td>
            <td><code>oom_limit</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>If non-zero, any process that uses more than this amount of memory in bytes will raise an
OOM error. Use 0 to disable the limit. Defaults to 2 GB.</p>

</td>
        </tr><tr id="Options.purge_interval">
            <td>12</td>
            <td><code>purge_interval</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>If non-zero, purge the sanitizer's allocator quarantine and reclaim memory periodically
between runs after an interval of this many seconds. Use 0 to disable allocator purging.
Default to 1.</p>

</td>
        </tr><tr id="Options.malloc_exitcode">
            <td>13</td>
            <td><code>malloc_exitcode</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Exit code used by the instrumented process if it encounters a bad allocation. Set this
if the target already uses the default for another reason. Defaults to 2000.</p>

</td>
        </tr><tr id="Options.death_exitcode">
            <td>14</td>
            <td><code>death_exitcode</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Exit code used by the instrumented process if it encounters a sanitizer error. Set this
if the target already uses the default for another reason. Defaults to 2001.</p>

</td>
        </tr><tr id="Options.leak_exitcode">
            <td>15</td>
            <td><code>leak_exitcode</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Exit code used by the instrumented process if it encounters a leak. Set this if the target
already uses the default for another reason. Defaults to 2002.</p>

</td>
        </tr><tr id="Options.oom_exitcode">
            <td>16</td>
            <td><code>oom_exitcode</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>Exit code used by the instrumented process if it exceeds the OOM limit. Set this if the
target already uses the default for another reason. Defaults to 2003.</p>

</td>
        </tr><tr id="Options.pulse_interval">
            <td>17</td>
            <td><code>pulse_interval</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>If non-zero, the engine will periodically update any added monitors after this duration.
Defaults to 20.</p>

</td>
        </tr></table>

### Status  {#Status data-text="Status"}


*Defined in [fuchsia.fuzzer/status.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/status.fidl;l=69)*

<p>See |Controller.GetStatus|.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Status.running">
            <td>1</td>
            <td><code>running</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the fuzzer is working on a commands, e.g. it is fuzzing.</p>

</td>
        </tr><tr id="Status.runs">
            <td>2</td>
            <td><code>runs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of runs performed so far.</p>

</td>
        </tr><tr id="Status.elapsed">
            <td>3</td>
            <td><code>elapsed</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Time spent so far, in seconds.</p>

</td>
        </tr><tr id="Status.covered_pcs">
            <td>4</td>
            <td><code>covered_pcs</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of program edges covered so far.</p>

</td>
        </tr><tr id="Status.covered_features">
            <td>5</td>
            <td><code>covered_features</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of opaque features encountered so far.</p>

</td>
        </tr><tr id="Status.corpus_num_inputs">
            <td>6</td>
            <td><code>corpus_num_inputs</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of inputs in the &quot;live&quot; corpus.</p>

</td>
        </tr><tr id="Status.corpus_total_size">
            <td>7</td>
            <td><code>corpus_total_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total size of the inputs in the &quot;live&quot; corpus.</p>

</td>
        </tr><tr id="Status.process_stats">
            <td>8</td>
            <td><code>process_stats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProcessStats'>ProcessStats</a>&gt;[256]</code>
            </td>
            <td><p>Information about the instrumented processes attached to the engine.</p>

</td>
        </tr></table>



## **UNIONS**

### Controller_Cleanse_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_Cleanse_Result data-text="Controller_Cleanse_Result"}
*Defined in [fuchsia.fuzzer/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/controller.fidl;l=172)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_Cleanse_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Cleanse_Response'>Controller_Cleanse_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_Cleanse_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_Execute_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_Execute_Result data-text="Controller_Execute_Result"}
*Defined in [fuchsia.fuzzer/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/controller.fidl;l=145)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_Execute_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Execute_Response'>Controller_Execute_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_Execute_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_Fuzz_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_Fuzz_Result data-text="Controller_Fuzz_Result"}
*Defined in [fuchsia.fuzzer/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/controller.fidl;l=193)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_Fuzz_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Fuzz_Response'>Controller_Fuzz_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_Fuzz_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_Minimize_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_Minimize_Result data-text="Controller_Minimize_Result"}
*Defined in [fuchsia.fuzzer/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/controller.fidl;l=161)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_Minimize_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Minimize_Response'>Controller_Minimize_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_Minimize_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_PROCESS_STATS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/status.fidl;l=66">MAX_PROCESS_STATS</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Identifier">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/fuzzing/fidl/process.fidl;l=11">Identifier</a></td>
            <td>
                <code>array</code>[<code>2</code>]</td>
            <td><p>Feedback is uniquely identified by a pair of 64 bit keys.</p>

</td>
        </tr></table>

