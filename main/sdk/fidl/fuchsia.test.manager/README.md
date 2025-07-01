<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.test.manager

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 16</span></div>


## **PROTOCOLS**

## CaseIterator {#CaseIterator}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=582)*
<p>Iterator for listing available test cases.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>


### GetNext {#CaseIterator.GetNext}

<p>Returns the next batch of test cases when they are available. Returns the empty vector
to indicate that the iteration is complete.</p>



#### Request {#CaseIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#CaseIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>cases</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Case'>Case</a>&gt;</code>
            </td>
        </tr>
</table>

## DebugDataIterator {#DebugDataIterator}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=475)*
<p>An iterator protocol over which a client may retrieve debug data information.</p>


### GetNext {#DebugDataIterator.GetNext}

<p>Retrieve the next batch of debug data. This is a hanging get; if no data is
immediately available, the call hangs until data is available. After all data has
been returned, the call returns an empty vector.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span></div>



#### Request {#DebugDataIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#DebugDataIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DebugData'>DebugData</a>&gt;</code>
            </td>
        </tr>
</table>

### GetNextCompressed {#DebugDataIterator.GetNextCompressed}

<p>Retrieve the next batch of debug data (compressed using zstd). This is
a hanging get; if no data is immediately available, the call hangs until
data is available. After all data has been returned, the call returns an empty vector.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#DebugDataIterator.GetNextCompressed_Request}

&lt;EMPTY&gt;


#### Response {#DebugDataIterator.GetNextCompressed_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DebugData'>DebugData</a>&gt;</code>
            </td>
        </tr>
</table>

## EarlyBootProfile {#EarlyBootProfile}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=546)*
<p>Protocol to manage Early boot profiles. This should be called by our clients
after running all the tests.</p>


### RegisterWatcher {#EarlyBootProfile.RegisterWatcher}

<p>Register iterator for watching early boot profiles.</p>



#### Request {#EarlyBootProfile.RegisterWatcher_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#DebugDataIterator'>DebugDataIterator</a></code>
            </td>
        </tr>
</table>


## Query {#Query}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=558)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>


### Enumerate {#Query.Enumerate}

<p>Enumerates test cases.</p>



#### Request {#Query.Enumerate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>test_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#CaseIterator'>CaseIterator</a></code>
            </td>
        </tr>
</table>


#### Response {#Query.Enumerate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Query_Enumerate_Result'>Query_Enumerate_Result</a></code>
            </td>
        </tr>
</table>

### EnumerateInRealm {#Query.EnumerateInRealm}

<p>Enumerates test cases in non-hermetic tests.</p>



#### Request {#Query.EnumerateInRealm_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>test_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr>
        <tr>
            <td><code>realm</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Realm'>Realm</a></code>
            </td>
        </tr>
        <tr>
            <td><code>offers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Offer'>Offer</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>test_collection</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#CaseIterator'>CaseIterator</a></code>
            </td>
        </tr>
</table>


#### Response {#Query.EnumerateInRealm_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Query_EnumerateInRealm_Result'>Query_EnumerateInRealm_Result</a></code>
            </td>
        </tr>
</table>

## RunBuilder {#RunBuilder}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=605)*
<p>This is the entry point of running test suites. A test &quot;run&quot; consists of
multiple test &quot;suites&quot; which consists of running multiple &quot;test cases&quot;.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>


### AddSuite {#RunBuilder.AddSuite}

<p>Add a suite to this run. A suite is a component that implements
<code>fuchsia.test.Suite</code>. Implementors of this API will talk to test suites
using &quot;Suite&quot; protocol and return results using <code>controller</code>. The
controller is also used to control the execution of the test suite.</p>



#### Request {#RunBuilder.AddSuite_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>test_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#RunOptions'>RunOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#SuiteController'>SuiteController</a></code>
            </td>
        </tr>
</table>


### AddSuiteInRealm {#RunBuilder.AddSuiteInRealm}

<p>Add a suite to this run which would run in provided 'realm'. A suite is
a component that implements <code>fuchsia.test.Suite</code>. Implementors of this
API will talk to test suites using &quot;Suite&quot; protocol and return results
using <code>controller</code>. The controller is also used to control the execution
of the test suite.</p>



#### Request {#RunBuilder.AddSuiteInRealm_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>realm</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Realm'>Realm</a></code>
            </td>
        </tr>
        <tr>
            <td><code>offers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Offer'>Offer</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>test_collection</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>test_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#RunOptions'>RunOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#SuiteController'>SuiteController</a></code>
            </td>
        </tr>
</table>


### Build {#RunBuilder.Build}

<p>Build and schedule the run.</p>
<p>This runs all suites added with their respective filters and closes the
channel once it is done.</p>



#### Request {#RunBuilder.Build_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#RunController'>RunController</a></code>
            </td>
        </tr>
</table>


### WithSchedulingOptions {#RunBuilder.WithSchedulingOptions}

<p>Specify scheduling options used for this run.</p>



#### Request {#RunBuilder.WithSchedulingOptions_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#SchedulingOptions'>SchedulingOptions</a></code>
            </td>
        </tr>
</table>


## RunController {#RunController}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=731)*
<p>The server end will disconnect after all the suite runs have finished and
the events are drained.
If the client disconnects, the tests will be terminated immediately and all
results discarded.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>


### GetEvents {#RunController.GetEvents}

<p>Iterator over events for the run. This method is a hanging get; it
returns an empty vector only when there will be no further events
(the run completed).</p>



#### Request {#RunController.GetEvents_Request}

&lt;EMPTY&gt;


#### Response {#RunController.GetEvents_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RunEvent'>RunEvent</a>&gt;</code>
            </td>
        </tr>
</table>

### Kill {#RunController.Kill}

<p>Immediately terminate the run. RunController will disconnect after all
resources are released. This method will terminate tests even if they
are in progress.</p>



#### Request {#RunController.Kill_Request}

&lt;EMPTY&gt;


### Stop {#RunController.Stop}

<p>Stop the run gracefully. RunController will disconnect after all
resources are released and all the events in this controller are drained.
This method is used to allow the run to complete tests that are in progress,
but will prevent starting new tests.</p>



#### Request {#RunController.Stop_Request}

&lt;EMPTY&gt;


## SuiteController {#SuiteController}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=215)*
<p>Provides for control and monitoring of a running test suite started with <code>SuiteRunner.RunSuite</code>.</p>
<p>The server closes its end of the channel after the suite run has finished and all events have
been delivered via <code>WatchEvents</code>. If the client disconnects, the suite is terminated immediately
and all results discarded.</p>


### GetEvents {#SuiteController.GetEvents}

<p>Iterator over events for the run. This method is a hanging get; it
returns an empty vector only when there will be no further events
(the run completed).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>



#### Request {#SuiteController.GetEvents_Request}

&lt;EMPTY&gt;


#### Response {#SuiteController.GetEvents_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SuiteController_GetEvents_Result'>SuiteController_GetEvents_Result</a></code>
            </td>
        </tr>
</table>

### Kill {#SuiteController.Kill}

<p>Immediately terminate the run. SuiteController will disconnect after
all resources are released. This method will terminate tests even if
they are in progress.</p>



#### Request {#SuiteController.Kill_Request}

&lt;EMPTY&gt;


### Stop {#SuiteController.Stop}

<p>Stop the suite run gracefully. SuiteController will disconnect after
all resources are released and all the events in this controller are drained.</p>



#### Request {#SuiteController.Stop_Request}

&lt;EMPTY&gt;


### WatchEvents {#SuiteController.WatchEvents}

<p>Returns events when they're available using a hanging get pattern. Returns an empty
vector to indicate there will be no further events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>



#### Request {#SuiteController.WatchEvents_Request}

&lt;EMPTY&gt;


#### Response {#SuiteController.WatchEvents_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SuiteController_WatchEvents_Result'>SuiteController_WatchEvents_Result</a></code>
            </td>
        </tr>
</table>

## SuiteRunner {#SuiteRunner}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=93)*
<p>Runs test suites.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>


### Run {#SuiteRunner.Run}

<p>Run a test suite. A suite is a test component that implements <code>fuchsia.test.Suite</code>.</p>



#### Request {#SuiteRunner.Run_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>test_suite_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#RunSuiteOptions'>RunSuiteOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#SuiteController'>SuiteController</a></code>
            </td>
        </tr>
</table>


## TestCaseEnumerator {#TestCaseEnumerator}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=48)*
<p>Enumerates cases in test suites, which implement the <code>fuchsia.test.Suite</code> protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>


### Enumerate {#TestCaseEnumerator.Enumerate}

<p>Creates an iterator for test cases.</p>



#### Request {#TestCaseEnumerator.Enumerate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>test_suite_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#EnumerateTestCasesOptions'>EnumerateTestCasesOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#TestCaseIterator'>TestCaseIterator</a></code>
            </td>
        </tr>
</table>


#### Response {#TestCaseEnumerator.Enumerate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#TestCaseEnumerator_Enumerate_Result'>TestCaseEnumerator_Enumerate_Result</a></code>
            </td>
        </tr>
</table>

## TestCaseIterator {#TestCaseIterator}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=73)*
<p>Iterator for listing available test cases.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>


### GetNext {#TestCaseIterator.GetNext}

<p>Returns the next batch of test cases. Returns the empty vector to indicate that the
iteration is complete.</p>



#### Request {#TestCaseIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#TestCaseIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>test_cases</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TestCase'>TestCase</a>&gt;:1024</code>
            </td>
        </tr>
</table>


## **STRUCTS**

### CaseArtifact [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CaseArtifact data-text="CaseArtifact"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=856)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CaseArtifact.identifier">
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="CaseArtifact.artifact">
            <td><code>artifact</code></td>
            <td>
                <code><a class='link' href='#Artifact'>Artifact</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CaseFinished  {#CaseFinished data-text="CaseFinished"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=868)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CaseFinished.identifier">
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CaseFound  {#CaseFound data-text="CaseFound"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=842)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CaseFound.test_case_name">
            <td><code>test_case_name</code></td>
            <td>
                <code><a class='link' href='#CaseName'>CaseName</a></code>
            </td>
            <td><p>Name of this test case.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CaseFound.identifier">
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td><p>Used to identify this test case in subsequent payloads</p>
</td>
            <td>No default</td>
        </tr>
</table>

### CaseStarted  {#CaseStarted data-text="CaseStarted"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=851)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CaseStarted.identifier">
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CaseStopped  {#CaseStopped data-text="CaseStopped"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=862)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CaseStopped.identifier">
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="CaseStopped.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#CaseStatus'>CaseStatus</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DirectoryAndToken [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirectoryAndToken data-text="DirectoryAndToken"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=464)*
<p>A handle to a directory and a token used to indicate when the client has
completed inspecting the directory. The server end will retain all resources,
such as subdirectories and files, within |directory| while |release_fence| remains open.
|release_fence| is used instead of observing the |directory| channel directly as it
is possible to clone and open new channels to the same directory.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DirectoryAndToken.directory">
            <td><code>directory</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p><code>Directory</code> channel providing access to the directory. This channel should not be used
after <code>release_fence</code> is closed.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DirectoryAndToken.token">
            <td><code>token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>An eventpair handle used to control the retention of the directory. When this handle is
closed, the directory is no longer retained.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Query_EnumerateInRealm_Response  {#Query_EnumerateInRealm_Response data-text="Query_EnumerateInRealm_Response"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=577)*

&lt;EMPTY&gt;

### Query_Enumerate_Response  {#Query_Enumerate_Response data-text="Query_Enumerate_Response"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=563)*

&lt;EMPTY&gt;

### RunStarted  {#RunStarted data-text="RunStarted"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=772)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

&lt;EMPTY&gt;

### RunStopped  {#RunStopped data-text="RunStopped"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=775)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

&lt;EMPTY&gt;

### Stderr [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Stderr data-text="Stderr"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=933)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Stderr.socket">
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Stdout [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Stdout data-text="Stdout"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=928)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Stdout.socket">
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SuiteArtifact [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SuiteArtifact data-text="SuiteArtifact"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=873)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SuiteArtifact.artifact">
            <td><code>artifact</code></td>
            <td>
                <code><a class='link' href='#Artifact'>Artifact</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SuiteController_GetEvents_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SuiteController_GetEvents_Response data-text="SuiteController_GetEvents_Response"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=236)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SuiteController_GetEvents_Response.events">
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SuiteEvent'>SuiteEvent</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SuiteController_WatchEvents_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SuiteController_WatchEvents_Response data-text="SuiteController_WatchEvents_Response"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=228)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SuiteController_WatchEvents_Response.events">
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Event'>Event</a>&gt;:1024</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SuiteStarted  {#SuiteStarted data-text="SuiteStarted"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=839)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

&lt;EMPTY&gt;

### SuiteStopped  {#SuiteStopped data-text="SuiteStopped"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=878)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SuiteStopped.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#SuiteStatus'>SuiteStatus</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestCaseEnumerator_Enumerate_Response  {#TestCaseEnumerator_Enumerate_Response data-text="TestCaseEnumerator_Enumerate_Response"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=59)*

&lt;EMPTY&gt;


## **ENUMS**

### CaseStatus [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CaseStatus data-text="CaseStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=884)*
<p>Represent status of a test case run execution.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CaseStatus.PASSED">
<td><h3 id="CaseStatus.PASSED" class="add-link hide-from-toc">PASSED</h3></td>
            <td><code>0</code></td>
            <td><p>The test case passed.</p>
</td>
        </tr>
        <tr id="CaseStatus.FAILED">
<td><h3 id="CaseStatus.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>1</code></td>
            <td><p>Test case failed.</p>
</td>
        </tr>
        <tr id="CaseStatus.TIMED_OUT">
<td><h3 id="CaseStatus.TIMED_OUT" class="add-link hide-from-toc">TIMED_OUT</h3></td>
            <td><code>2</code></td>
            <td><p>Test case timed out.</p>
</td>
        </tr>
        <tr id="CaseStatus.SKIPPED">
<td><h3 id="CaseStatus.SKIPPED" class="add-link hide-from-toc">SKIPPED</h3></td>
            <td><code>3</code></td>
            <td><p>Test case was skipped.</p>
</td>
        </tr>
        <tr id="CaseStatus.ERROR">
<td><h3 id="CaseStatus.ERROR" class="add-link hide-from-toc">ERROR</h3></td>
            <td><code>4</code></td>
            <td><p>Suite implementation did not return status.</p>
</td>
        </tr>
</table>

### LaunchError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LaunchError data-text="LaunchError"}
Type: <code>uint32</code>

*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=503)*
<p>Error for <code>LaunchSuite</code> call.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LaunchError.RESOURCE_UNAVAILABLE">
<td><h3 id="LaunchError.RESOURCE_UNAVAILABLE" class="add-link hide-from-toc">RESOURCE_UNAVAILABLE</h3></td>
            <td><code>1</code></td>
            <td><p>There were insufficient resources to perform the operation.</p>
</td>
        </tr>
        <tr id="LaunchError.INSTANCE_CANNOT_RESOLVE">
<td><h3 id="LaunchError.INSTANCE_CANNOT_RESOLVE" class="add-link hide-from-toc">INSTANCE_CANNOT_RESOLVE</h3></td>
            <td><code>2</code></td>
            <td><p>Cannot resolve <code>test_suite_url</code>.</p>
</td>
        </tr>
        <tr id="LaunchError.INVALID_ARGS">
<td><h3 id="LaunchError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>3</code></td>
            <td><p>Invalid argument(s) passed.</p>
</td>
        </tr>
        <tr id="LaunchError.FAILED_TO_CONNECT_TO_TEST_SUITE">
<td><h3 id="LaunchError.FAILED_TO_CONNECT_TO_TEST_SUITE" class="add-link hide-from-toc">FAILED_TO_CONNECT_TO_TEST_SUITE</h3></td>
            <td><code>4</code></td>
            <td><p>Failed to connect to the <code>fuchsia.test.TestSuite</code> that the test should
expose.</p>
</td>
        </tr>
        <tr id="LaunchError.CASE_ENUMERATION">
<td><h3 id="LaunchError.CASE_ENUMERATION" class="add-link hide-from-toc">CASE_ENUMERATION</h3></td>
            <td><code>5</code></td>
            <td><p>Failed to enumerate tests.</p>
</td>
        </tr>
        <tr id="LaunchError.INTERNAL_ERROR">
<td><h3 id="LaunchError.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>6</code></td>
            <td><p>Some internal error occurred. Something wrong with test manager setup.
Check logs and report bug.</p>
</td>
        </tr>
        <tr id="LaunchError.NO_MATCHING_CASES">
<td><h3 id="LaunchError.NO_MATCHING_CASES" class="add-link hide-from-toc">NO_MATCHING_CASES</h3></td>
            <td><code>7</code></td>
            <td><p>No test cases matched the specified test filters. This error is only
returned when a test filter is specified. In the case of a test suite
with no test cases, the suite will pass.</p>
</td>
        </tr>
        <tr id="LaunchError.INVALID_MANIFEST">
<td><h3 id="LaunchError.INVALID_MANIFEST" class="add-link hide-from-toc">INVALID_MANIFEST</h3></td>
            <td><code>8</code></td>
            <td><p>Test manifest is invalid.</p>
</td>
        </tr>
</table>

### LogsIteratorOption [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LogsIteratorOption data-text="LogsIteratorOption"}
Type: <code>uint32</code>

*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=781)*
<p>Option which specifies which kind of iterator the client supports</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LogsIteratorOption.BATCH_ITERATOR">
<td><h3 id="LogsIteratorOption.BATCH_ITERATOR" class="add-link hide-from-toc">BATCH_ITERATOR</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="LogsIteratorOption.ARCHIVE_ITERATOR">
<td><h3 id="LogsIteratorOption.ARCHIVE_ITERATOR" class="add-link hide-from-toc">ARCHIVE_ITERATOR</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="LogsIteratorOption.SOCKET_BATCH_ITERATOR">
<td><h3 id="LogsIteratorOption.SOCKET_BATCH_ITERATOR" class="add-link hide-from-toc">SOCKET_BATCH_ITERATOR</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### LogsIteratorType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LogsIteratorType data-text="LogsIteratorType"}
Type: <code>uint32</code>

*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=197)*
<p>Enumeration of alternative log iteration mechanisms.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LogsIteratorType.BATCH">
<td><h3 id="LogsIteratorType.BATCH" class="add-link hide-from-toc">BATCH</h3></td>
            <td><code>1</code></td>
            <td><p>Indicates use of <code>fuchsia.diagnostics.BatchIterator</code>. This iterator type employs
VMOs, which yields the best performance locally but cannot be used remotely (e.g.
from the host). When this type is selected, artifacts of type <code>log</code> will have values
that use the <code>batch</code> variant of the <code>Syslog</code> union.</p>
</td>
        </tr>
        <tr id="LogsIteratorType.SOCKET">
<td><h3 id="LogsIteratorType.SOCKET" class="add-link hide-from-toc">SOCKET</h3></td>
            <td><code>2</code></td>
            <td><p>Indicates the use of a socket as described in <code>fuchsia.diagnostics.host.ArchiveAccessor</code>.
can be used remote (e.g. from the host). When this type is selected. artifacts of type
<code>log</code> will have values that use the <code>stream</code> variant of the <code>Syslog</code> union.</p>
</td>
        </tr>
</table>

### SuiteResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SuiteResult data-text="SuiteResult"}
Type: <code>uint32</code>

*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=397)*
<p>Represents the result of a suite run.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SuiteResult.FINISHED">
<td><h3 id="SuiteResult.FINISHED" class="add-link hide-from-toc">FINISHED</h3></td>
            <td><code>1</code></td>
            <td><p>The suite finished normally, with all test case results being either <code>SKIPPED</code> or <code>PASSED</code>.</p>
</td>
        </tr>
        <tr id="SuiteResult.FAILED">
<td><h3 id="SuiteResult.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>2</code></td>
            <td><p>The suite finished normally, with some test case results being neither <code>SKIPPED</code> nor
<code>PASSED</code>.</p>
</td>
        </tr>
        <tr id="SuiteResult.DID_NOT_FINISH">
<td><h3 id="SuiteResult.DID_NOT_FINISH" class="add-link hide-from-toc">DID_NOT_FINISH</h3></td>
            <td><code>3</code></td>
            <td><p>Suite implementation crashed, did not send <code>Finish</code> event, or did not report
test case result for one or more test cases.</p>
</td>
        </tr>
        <tr id="SuiteResult.TIMED_OUT">
<td><h3 id="SuiteResult.TIMED_OUT" class="add-link hide-from-toc">TIMED_OUT</h3></td>
            <td><code>4</code></td>
            <td><p>The overall suite run timed out .</p>
</td>
        </tr>
        <tr id="SuiteResult.STOPPED">
<td><h3 id="SuiteResult.STOPPED" class="add-link hide-from-toc">STOPPED</h3></td>
            <td><code>5</code></td>
            <td><p>The suite run was stopped.</p>
</td>
        </tr>
        <tr id="SuiteResult.INTERNAL_ERROR">
<td><h3 id="SuiteResult.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
</table>

### SuiteStatus [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SuiteStatus data-text="SuiteStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=906)*
<p>Represents status of a suite run. This ordering is the explicit ordering of
preference, from lowest priority to highest priority.
for example, if all Cases PASSED except one that FAILED, the status for the
whole suite will be FAILED.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SuiteStatus.PASSED">
<td><h3 id="SuiteStatus.PASSED" class="add-link hide-from-toc">PASSED</h3></td>
            <td><code>0</code></td>
            <td><p>All tests cases passed/skipped.</p>
</td>
        </tr>
        <tr id="SuiteStatus.FAILED">
<td><h3 id="SuiteStatus.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>1</code></td>
            <td><p>At least one test case in the suite failed.</p>
</td>
        </tr>
        <tr id="SuiteStatus.DID_NOT_FINISH">
<td><h3 id="SuiteStatus.DID_NOT_FINISH" class="add-link hide-from-toc">DID_NOT_FINISH</h3></td>
            <td><code>3</code></td>
            <td><p>Suite implementation crashed, did not send <code>Finish</code> event, or did not report
test case status for one or more test cases.</p>
</td>
        </tr>
        <tr id="SuiteStatus.TIMED_OUT">
<td><h3 id="SuiteStatus.TIMED_OUT" class="add-link hide-from-toc">TIMED_OUT</h3></td>
            <td><code>4</code></td>
            <td><p>At least one test case in the suite timed out.</p>
</td>
        </tr>
        <tr id="SuiteStatus.STOPPED">
<td><h3 id="SuiteStatus.STOPPED" class="add-link hide-from-toc">STOPPED</h3></td>
            <td><code>5</code></td>
            <td><p>The test suite was stopped.</p>
</td>
        </tr>
        <tr id="SuiteStatus.INTERNAL_ERROR">
<td><h3 id="SuiteStatus.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
</table>

### TestCaseResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TestCaseResult data-text="TestCaseResult"}
Type: <code>uint32</code>

*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=378)*
<p>Represent the result of a test case run.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TestCaseResult.SKIPPED">
<td><h3 id="TestCaseResult.SKIPPED" class="add-link hide-from-toc">SKIPPED</h3></td>
            <td><code>1</code></td>
            <td><p>Test case was skipped.</p>
</td>
        </tr>
        <tr id="TestCaseResult.PASSED">
<td><h3 id="TestCaseResult.PASSED" class="add-link hide-from-toc">PASSED</h3></td>
            <td><code>2</code></td>
            <td><p>The test case passed.</p>
</td>
        </tr>
        <tr id="TestCaseResult.FAILED">
<td><h3 id="TestCaseResult.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>3</code></td>
            <td><p>Test case failed.</p>
</td>
        </tr>
        <tr id="TestCaseResult.TIMED_OUT">
<td><h3 id="TestCaseResult.TIMED_OUT" class="add-link hide-from-toc">TIMED_OUT</h3></td>
            <td><code>4</code></td>
            <td><p>Test case timed out.</p>
</td>
        </tr>
        <tr id="TestCaseResult.ERROR">
<td><h3 id="TestCaseResult.ERROR" class="add-link hide-from-toc">ERROR</h3></td>
            <td><code>5</code></td>
            <td><p>Suite implementation did not return a result for the test case.</p>
</td>
        </tr>
</table>


## **TABLES**

### Case  {#Case data-text="Case"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=592)*
<p>Description of an enumerated test case.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Case.name">
<td><h3 id="Case.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#CaseName'>CaseName</a></code>
            </td>
            <td><p>Name of the test case.</p>
</td>
        </tr>
</table>

### CustomArtifact [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CustomArtifact data-text="CustomArtifact"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=450)*
<p>Describes a directory containing 'custom' (unclassified) artifacts produced by a test.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CustomArtifact.component_moniker">
<td><h3 id="CustomArtifact.component_moniker" class="add-link hide-from-toc">1</h3></td>
            <td><code>component_moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td><p>The moniker of the component that produced the directory, relative to
the root of the test realm.</p>
</td>
        </tr>
        <tr id="CustomArtifact.directory_and_token">
<td><h3 id="CustomArtifact.directory_and_token" class="add-link hide-from-toc">2</h3></td>
            <td><code>directory_and_token</code></td>
            <td>
                <code><a class='link' href='#DirectoryAndToken'>DirectoryAndToken</a></code>
            </td>
            <td><p>A directory containing the artifacts.</p>
</td>
        </tr>
</table>

### DebugData [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DebugData data-text="DebugData"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=494)*
<p>Describes available debug data.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugData.name">
<td><h3 id="DebugData.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:512</code>
            </td>
            <td><p>Name of the file. Must be unique per <code>DebugDataIterator</code>.</p>
</td>
        </tr>
        <tr id="DebugData.socket">
<td><h3 id="DebugData.socket" class="add-link hide-from-toc">2</h3></td>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Socket over which the file may be accessed.</p>
</td>
        </tr>
</table>

### EnumerateTestCasesOptions [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#EnumerateTestCasesOptions data-text="EnumerateTestCasesOptions"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=64)*
<p>Options specifying how test cases should be enumerated.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EnumerateTestCasesOptions.realm_options">
<td><h3 id="EnumerateTestCasesOptions.realm_options" class="add-link hide-from-toc">1</h3></td>
            <td><code>realm_options</code></td>
            <td>
                <code><a class='link' href='#RealmOptions'>RealmOptions</a></code>
            </td>
            <td><p>Specifies the realm in which to enumerate test cases. If this field is not supplied, the
test cases will be enumerated in a hermetic realm inside the test manager. This option is
used by clients that require non-hermetic realms or test realms with custom runners.</p>
</td>
        </tr>
</table>

### Event [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Event data-text="Event"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=243)*
<p>An event delivered via <code>SuiteController.WatchEvents</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Event.timestamp">
<td><h3 id="Event.timestamp" class="add-link hide-from-toc">1</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>The time at which the event occurred.</p>
</td>
        </tr>
        <tr id="Event.details">
<td><h3 id="Event.details" class="add-link hide-from-toc">2</h3></td>
            <td><code>details</code></td>
            <td>
                <code><a class='link' href='#EventDetails'>EventDetails</a></code>
            </td>
            <td><p>The details of the event.</p>
</td>
        </tr>
</table>

### RealmOptions [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmOptions data-text="RealmOptions"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=184)*
<p>Options specifying the realm in which a test suite should be run. These options are
used by clients that require non-hermetic realms or test realms with custom runners.
See [https://fuchsia.dev/fuchsia-src/development/testing/components/create_test_realm]
and [https://fuchsia.dev/fuchsia-src/development/testing/components/test_runner_framework#non-hermetic_tests]
for details.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmOptions.realm">
<td><h3 id="RealmOptions.realm" class="add-link hide-from-toc">1</h3></td>
            <td><code>realm</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Realm'>Realm</a></code>
            </td>
            <td><p>The realm which contains the collection in which to launch the test. This field is required.</p>
</td>
        </tr>
        <tr id="RealmOptions.offers">
<td><h3 id="RealmOptions.offers" class="add-link hide-from-toc">2</h3></td>
            <td><code>offers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Offer'>Offer</a>&gt;:1024</code>
            </td>
            <td><p>All offers from the realm to the test collection. This field is required.</p>
</td>
        </tr>
        <tr id="RealmOptions.test_collection">
<td><h3 id="RealmOptions.test_collection" class="add-link hide-from-toc">3</h3></td>
            <td><code>test_collection</code></td>
            <td>
                <code>string:255</code>
            </td>
            <td><p>The test collection in which to launch the test. This field is required.</p>
</td>
        </tr>
</table>

### RunEvent [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RunEvent data-text="RunEvent"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=752)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RunEvent.timestamp">
<td><h3 id="RunEvent.timestamp" class="add-link hide-from-toc">1</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RunEvent.payload">
<td><h3 id="RunEvent.payload" class="add-link hide-from-toc">2</h3></td>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RunEventPayload'>RunEventPayload</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RunOptions  {#RunOptions data-text="RunOptions"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=650)*
<p>Optional additional instructions for executing a test suite.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RunOptions.run_disabled_tests">
<td><h3 id="RunOptions.run_disabled_tests" class="add-link hide-from-toc">1</h3></td>
            <td><code>run_disabled_tests</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, test cases that have been disabled by the test author
will nonetheless be executed. Defaults to false.</p>
</td>
        </tr>
        <tr id="RunOptions.parallel">
<td><h3 id="RunOptions.parallel" class="add-link hide-from-toc">2</h3></td>
            <td><code>parallel</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Defines maximum number of test cases to run simultaneously.
If unspecified, the default behavior is chosen by the <code>Suite</code>
implementation.</p>
</td>
        </tr>
        <tr id="RunOptions.arguments">
<td><h3 id="RunOptions.arguments" class="add-link hide-from-toc">3</h3></td>
            <td><code>arguments</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>Optional arguments to pass to the test.
Test runners will decide how to pass these arguments to tests.</p>
</td>
        </tr>
        <tr id="RunOptions.timeout">
<td><h3 id="RunOptions.timeout" class="add-link hide-from-toc">4</h3></td>
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Timeout in seconds for the entire suite.</p>
</td>
        </tr>
        <tr id="RunOptions.case_filters_to_run">
<td><h3 id="RunOptions.case_filters_to_run" class="add-link hide-from-toc">5</h3></td>
            <td><code>case_filters_to_run</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>glob case filter. This filter will match based on glob pattern
[https://en.wikipedia.org/wiki/Glob_(programming)].
Only test cases matching at least one pattern will be run. In
addition, negative filters may be specified by prepending '-'. When
negative filters are specified, test cases matching the negative filter
are excluded.
The behavior of combinations of these filters is as follows:</p>
<ul>
<li>When no filters are specified, all test cases are run.</li>
<li>When only positive filters are specified, test cases that match at
least one filter are run.</li>
<li>When only negative filters are specified, test cases that match none
of the filters are run.</li>
<li>When both positive and negative filters are specified, test cases
that match at least one positive filter, but do not match any
negative filters, are run.</li>
</ul>
<p>For example, given that a suite has the test cases <code>Foo.Test1</code>,
<code>Foo.Test2</code>, <code>Bar.Test1</code>, and <code>Bar.Test2</code>:</p>
<ul>
<li>The filters <code>[&quot;Foo.*&quot;]</code> will execute <code>Foo.Test1</code> and <code>Foo.Test2</code>.</li>
<li>The filters <code>[&quot;-Foo.*&quot;]</code> will execute <code>Bar.Test1</code> and <code>Bar.Test2</code>.</li>
<li>The filters <code>[&quot;Foo.*&quot;, &quot;-*.Test1&quot;]</code> will execute <code>Foo.Test2</code>.</li>
</ul>
</td>
        </tr>
        <tr id="RunOptions.log_iterator">
<td><h3 id="RunOptions.log_iterator" class="add-link hide-from-toc">6</h3></td>
            <td><code>log_iterator</code></td>
            <td>
                <code><a class='link' href='#LogsIteratorOption'>LogsIteratorOption</a></code>
            </td>
            <td><p>Defines what kind of log iterator the client supports. Default value is
Batch iterator.</p>
</td>
        </tr>
        <tr id="RunOptions.log_interest">
<td><h3 id="RunOptions.log_interest" class="add-link hide-from-toc">7</h3></td>
            <td><code>log_interest</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#LogInterestSelector'>LogInterestSelector</a>&gt;:64</code>
            </td>
            <td><p>Configures the minimum severity for the components under test.</p>
</td>
        </tr>
        <tr id="RunOptions.break_on_failure">
<td><h3 id="RunOptions.break_on_failure" class="add-link hide-from-toc">8</h3></td>
            <td><code>break_on_failure</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the test runner should halt (if supported) the test suite when
a failure is encountered such that a debugger may attach to the process
in the future. Test runners may safely ignore this if they do not
support stopping running test suites.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="RunOptions.no_exception_channel">
<td><h3 id="RunOptions.no_exception_channel" class="add-link hide-from-toc">9</h3></td>
            <td><code>no_exception_channel</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, indicates the test creates an exception channel. In this case, the test manager
will refrain from creating its own exception channels to avoid conflicts. Default value
is false.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>
</td>
        </tr>
</table>

### RunSuiteOptions [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RunSuiteOptions data-text="RunSuiteOptions"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=110)*
<p>Options specifying how a test suite should be run.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RunSuiteOptions.realm_options">
<td><h3 id="RunSuiteOptions.realm_options" class="add-link hide-from-toc">1</h3></td>
            <td><code>realm_options</code></td>
            <td>
                <code><a class='link' href='#RealmOptions'>RealmOptions</a></code>
            </td>
            <td><p>Specifies the realm in which to run the test suite. If this field is not supplied, the
test will run in a hermetic realm inside the test manager.  This option is
used by clients that require non-hermetic realms or test realms with custom runners.</p>
</td>
        </tr>
        <tr id="RunSuiteOptions.run_disabled_tests">
<td><h3 id="RunSuiteOptions.run_disabled_tests" class="add-link hide-from-toc">2</h3></td>
            <td><code>run_disabled_tests</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, test cases that have been disabled by the test author will
nonetheless be executed. This value is false by default.</p>
</td>
        </tr>
        <tr id="RunSuiteOptions.max_concurrent_test_case_runs">
<td><h3 id="RunSuiteOptions.max_concurrent_test_case_runs" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_concurrent_test_case_runs</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Defines the maximum number of test cases to run concurrently. If unspecified, the
test suite component decides this value.</p>
</td>
        </tr>
        <tr id="RunSuiteOptions.arguments">
<td><h3 id="RunSuiteOptions.arguments" class="add-link hide-from-toc">4</h3></td>
            <td><code>arguments</code></td>
            <td>
                <code>vector&lt;string:16384&gt;:4095</code>
            </td>
            <td><p>Command-line arguments to pass to the test. Test runners decide how to pass these
arguments to tests. This value is an empty vector (no arguments) by default.</p>
</td>
        </tr>
        <tr id="RunSuiteOptions.timeout">
<td><h3 id="RunSuiteOptions.timeout" class="add-link hide-from-toc">5</h3></td>
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Timeout for the entire suite run. If unspecified, there is no timeout, and the suite run
may hang indefinitely.</p>
</td>
        </tr>
        <tr id="RunSuiteOptions.test_case_filters">
<td><h3 id="RunSuiteOptions.test_case_filters" class="add-link hide-from-toc">6</h3></td>
            <td><code>test_case_filters</code></td>
            <td>
                <code>vector&lt;string:4096&gt;:1024</code>
            </td>
            <td><p>Test case filters as glob patterns [https://en.wikipedia.org/wiki/Glob_(programming)].
Negative filters may be specified by prepending '-'. This value is an empty vector
(no filters) by default.</p>
<p>A given test case is run if both of the following are true:</p>
<ul>
<li>No positive filters are specfied, or the test case matches one of the positive filters.</li>
<li>The test case does not match any specified negative filter.</li>
</ul>
<p>For example, given that a suite has the test cases <code>Foo.Test1</code>, <code>Foo.Test2</code>, <code>Bar.Test1</code>,
and <code>Bar.Test2</code>:</p>
<ul>
<li>The filters <code>[&quot;Foo.*&quot;]</code> will execute <code>Foo.Test1</code> and <code>Foo.Test2</code>.</li>
<li>The filters <code>[&quot;-Foo.*&quot;]</code> will execute <code>Bar.Test1</code> and <code>Bar.Test2</code>.</li>
<li>The filters <code>[&quot;Foo.*&quot;, &quot;-*.Test1&quot;]</code> will execute <code>Foo.Test2</code>.</li>
</ul>
</td>
        </tr>
        <tr id="RunSuiteOptions.logs_iterator_type">
<td><h3 id="RunSuiteOptions.logs_iterator_type" class="add-link hide-from-toc">7</h3></td>
            <td><code>logs_iterator_type</code></td>
            <td>
                <code><a class='link' href='#LogsIteratorType'>LogsIteratorType</a></code>
            </td>
            <td><p>Specifies what kind of iterator the client will use for retrieving logs. This value is
<code>BATCH</code> by default.</p>
</td>
        </tr>
        <tr id="RunSuiteOptions.log_interest">
<td><h3 id="RunSuiteOptions.log_interest" class="add-link hide-from-toc">8</h3></td>
            <td><code>log_interest</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#LogInterestSelector'>LogInterestSelector</a>&gt;:64</code>
            </td>
            <td><p>Configures the minimum severity to apply when filtering logs from the test suite
component.</p>
</td>
        </tr>
        <tr id="RunSuiteOptions.accumulate_debug_data">
<td><h3 id="RunSuiteOptions.accumulate_debug_data" class="add-link hide-from-toc">9</h3></td>
            <td><code>accumulate_debug_data</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, debug data collected for this run will be accumulated in test manager's
tmp folder with debug data collected in previous runs with this flag set true. Defaults
to false.</p>
<p>This option is used when many tests are run in a batch, and delivering the accumulated
data is more performant than delivering the debug data one test at a time.</p>
</td>
        </tr>
        <tr id="RunSuiteOptions.no_exception_channel">
<td><h3 id="RunSuiteOptions.no_exception_channel" class="add-link hide-from-toc">10</h3></td>
            <td><code>no_exception_channel</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, indicates the test creates an exception channel. In this case, the test manager
will refrain from creating its own exception channels to avoid conflicts. Default value
is false.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>
</td>
        </tr>
        <tr id="RunSuiteOptions.break_on_failure">
<td><h3 id="RunSuiteOptions.break_on_failure" class="add-link hide-from-toc">11</h3></td>
            <td><code>break_on_failure</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the test runner should halt (if supported) the test suite when
a failure is encountered such that a debugger may attach to the process
in the future. Test runners may safely ignore this if they do not
support stopping running test suites.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### SchedulingOptions  {#SchedulingOptions data-text="SchedulingOptions"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=714)*
<p>Optional instructions for how to execute and schedule suites in the test run.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SchedulingOptions.max_parallel_suites">
<td><h3 id="SchedulingOptions.max_parallel_suites" class="add-link hide-from-toc">1</h3></td>
            <td><code>max_parallel_suites</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The maximum number of hermetic test suites to run in parallel. If unspecified,
chosen by the server side.</p>
</td>
        </tr>
        <tr id="SchedulingOptions.accumulate_debug_data">
<td><h3 id="SchedulingOptions.accumulate_debug_data" class="add-link hide-from-toc">2</h3></td>
            <td><code>accumulate_debug_data</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, debug data collected for this run will be accumulated
with debug data collected in previous runs with this flag set true.
Defaults to false.</p>
</td>
        </tr>
</table>

### SuiteArtifactGeneratedEventDetails [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SuiteArtifactGeneratedEventDetails data-text="SuiteArtifactGeneratedEventDetails"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=361)*
<p>Details for <code>suite_artifact_generated</code> events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SuiteArtifactGeneratedEventDetails.artifact">
<td><h3 id="SuiteArtifactGeneratedEventDetails.artifact" class="add-link hide-from-toc">1</h3></td>
            <td><code>artifact</code></td>
            <td>
                <code><a class='link' href='#Artifact'>Artifact</a></code>
            </td>
            <td><p>Describes the artifact. This field will always be provided.</p>
</td>
        </tr>
</table>

### SuiteEvent [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SuiteEvent data-text="SuiteEvent"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=788)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SuiteEvent.timestamp">
<td><h3 id="SuiteEvent.timestamp" class="add-link hide-from-toc">1</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SuiteEvent.payload">
<td><h3 id="SuiteEvent.payload" class="add-link hide-from-toc">2</h3></td>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SuiteEventPayload'>SuiteEventPayload</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SuiteStartedEventDetails  {#SuiteStartedEventDetails data-text="SuiteStartedEventDetails"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=308)*
<p>Details for <code>suite_started</code> events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### SuiteStoppedEventDetails  {#SuiteStoppedEventDetails data-text="SuiteStoppedEventDetails"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=368)*
<p>Details for <code>suite_stopped</code> events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SuiteStoppedEventDetails.result">
<td><h3 id="SuiteStoppedEventDetails.result" class="add-link hide-from-toc">1</h3></td>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#SuiteResult'>SuiteResult</a></code>
            </td>
            <td><p>The suite result. This field will always be provided.</p>
</td>
        </tr>
</table>

### TestCase  {#TestCase data-text="TestCase"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=82)*
<p>Description of an enumerated test case.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TestCase.name">
<td><h3 id="TestCase.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#TestCaseName'>TestCaseName</a></code>
            </td>
            <td><p>Name of the test case.</p>
</td>
        </tr>
</table>

### TestCaseArtifactGeneratedEventDetails [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TestCaseArtifactGeneratedEventDetails data-text="TestCaseArtifactGeneratedEventDetails"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=331)*
<p>Details for <code>test_case_artifact_generated</code> events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TestCaseArtifactGeneratedEventDetails.test_case_id">
<td><h3 id="TestCaseArtifactGeneratedEventDetails.test_case_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>test_case_id</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td><p>The test case to which this event pertains. This event will be preceeded by a
'test_case found' event with a matching id. This field will always be provided.</p>
</td>
        </tr>
        <tr id="TestCaseArtifactGeneratedEventDetails.artifact">
<td><h3 id="TestCaseArtifactGeneratedEventDetails.artifact" class="add-link hide-from-toc">2</h3></td>
            <td><code>artifact</code></td>
            <td>
                <code><a class='link' href='#Artifact'>Artifact</a></code>
            </td>
            <td><p>Describes the artifact. This field will always be provided.</p>
</td>
        </tr>
</table>

### TestCaseFinishedEventDetails  {#TestCaseFinishedEventDetails data-text="TestCaseFinishedEventDetails"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=353)*
<p>Details for <code>test_case_finished</code> events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TestCaseFinishedEventDetails.test_case_id">
<td><h3 id="TestCaseFinishedEventDetails.test_case_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>test_case_id</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td><p>The test case to which this event pertains. This event will be preceeded by a
'test_case found' event with a matching id. This field will always be provided.</p>
</td>
        </tr>
</table>

### TestCaseFoundEventDetails  {#TestCaseFoundEventDetails data-text="TestCaseFoundEventDetails"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=312)*
<p>Details for <code>test_case_found</code> events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TestCaseFoundEventDetails.test_case_name">
<td><h3 id="TestCaseFoundEventDetails.test_case_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>test_case_name</code></td>
            <td>
                <code><a class='link' href='#TestCaseName'>TestCaseName</a></code>
            </td>
            <td><p>Name of the test case that was found. This field will always be provided.</p>
</td>
        </tr>
        <tr id="TestCaseFoundEventDetails.test_case_id">
<td><h3 id="TestCaseFoundEventDetails.test_case_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>test_case_id</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td><p>Identifies this test case in subsequent events. This field will always be provided
and is unique for a given <code>SuiteController</code>.</p>
</td>
        </tr>
</table>

### TestCaseStartedEventDetails  {#TestCaseStartedEventDetails data-text="TestCaseStartedEventDetails"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=323)*
<p>Details for <code>test_case_started</code> events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TestCaseStartedEventDetails.test_case_id">
<td><h3 id="TestCaseStartedEventDetails.test_case_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>test_case_id</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td><p>The test case to which this event pertains. This event will be preceeded by a
'test_case found' event with a matching id. This field will always be provided.</p>
</td>
        </tr>
</table>

### TestCaseStoppedEventDetails  {#TestCaseStoppedEventDetails data-text="TestCaseStoppedEventDetails"}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=342)*
<p>Details for <code>test_case_stopped</code> events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TestCaseStoppedEventDetails.test_case_id">
<td><h3 id="TestCaseStoppedEventDetails.test_case_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>test_case_id</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td><p>The test case to which this event pertains. This event will be preceeded by a
'test_case found' event with a matching id. This field will always be provided.</p>
</td>
        </tr>
        <tr id="TestCaseStoppedEventDetails.result">
<td><h3 id="TestCaseStoppedEventDetails.result" class="add-link hide-from-toc">2</h3></td>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestCaseResult'>TestCaseResult</a></code>
            </td>
            <td><p>The test case result. This field will always be provided.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Artifact [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Artifact data-text="Artifact"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=420)*
<p>Describes one or more artifacts.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Artifact.stdout">
<td><h3 id="Artifact.stdout" class="add-link hide-from-toc">1</h3></td>
            <td><code>stdout</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>The artifact is the 'stdout' stream of the suite or test case. The artifact is delivered via
a socket, the consumer end of which is provided here.</p>
</td>
        </tr>
        <tr id="Artifact.stderr">
<td><h3 id="Artifact.stderr" class="add-link hide-from-toc">2</h3></td>
            <td><code>stderr</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>The artifact is the 'stderr' stream of the suite or test case. The artifact is delivered via
a socket, the consumer end of which is provided here.</p>
</td>
        </tr>
        <tr id="Artifact.log">
<td><h3 id="Artifact.log" class="add-link hide-from-toc">3</h3></td>
            <td><code>log</code></td>
            <td>
                <code><a class='link' href='#Syslog'>Syslog</a></code>
            </td>
            <td><p>The artifact is the syslog of the suite or test case. The artifact is delivered using a batch
iterator or socket.</p>
</td>
        </tr>
        <tr id="Artifact.custom">
<td><h3 id="Artifact.custom" class="add-link hide-from-toc">4</h3></td>
            <td><code>custom</code></td>
            <td>
                <code><a class='link' href='#CustomArtifact'>CustomArtifact</a></code>
            </td>
            <td><p>The artifacts are one or more files in a directory and may be read using <code>fuchsia.io</code>.</p>
</td>
        </tr>
        <tr id="Artifact.debug_data">
<td><h3 id="Artifact.debug_data" class="add-link hide-from-toc">5</h3></td>
            <td><code>debug_data</code></td>
            <td>
                <code>client_end:<a class='link' href='#DebugDataIterator'>DebugDataIterator</a></code>
            </td>
            <td><p>The artifacts are debug data delivered using a <code>DebugDataIterator</code> channel.</p>
</td>
        </tr>
</table>

### EventDetails [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#EventDetails data-text="EventDetails"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=274)*
<p>Details of an event delivered via <code>SuiteController.GetEvents</code>.</p>
<p>A <code>suite_started</code> event always precedes any events relating to test cases, and a
<code>suite_stopped</code> event always follows any test case events. <code>suite_artifact_generated</code> may
occur at any point, including before <code>suite_started</code> and after <code>suite_stopped</code>.</p>
<p>A <code>test_case_found</code> event is produced for all test cases found in the suite.
If a particular test case run is enabled (based on <code>RunSuiteOptions.test_case_filters</code> and
<code>RunSuiteOptions.run_disabled_tests</code>), the following sequence is produced, regardless of whether
the test case is actually run, the run completes or whether or not it succeeds:</p>
<ul>
<li><code>test_case_found</code></li>
<li><code>test_case_started</code></li>
<li><code>test_case_stopped</code></li>
<li><code>test_case_finished</code></li>
</ul>
<p><code>test_case_artifact_generated</code> events for the test case may occur at any point after the
<code>test_case_found</code> event and before <code>test_case_finished</code> event for that test case. Note that
test case events for multiple events may be interleaved.</p>
<p>If a test case run is not enabled, only the <code>test_case_found</code> event will be produced for
that test case.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="EventDetails.suite_started">
<td><h3 id="EventDetails.suite_started" class="add-link hide-from-toc">1</h3></td>
            <td><code>suite_started</code></td>
            <td>
                <code><a class='link' href='#SuiteStartedEventDetails'>SuiteStartedEventDetails</a></code>
            </td>
            <td><p>Suite started execution.  <code>suite_artifact_generated</code> events may occur before this event.</p>
</td>
        </tr>
        <tr id="EventDetails.test_case_found">
<td><h3 id="EventDetails.test_case_found" class="add-link hide-from-toc">2</h3></td>
            <td><code>test_case_found</code></td>
            <td>
                <code><a class='link' href='#TestCaseFoundEventDetails'>TestCaseFoundEventDetails</a></code>
            </td>
            <td><p>A test_case was found. This is always the first event for a given test case.</p>
</td>
        </tr>
        <tr id="EventDetails.test_case_started">
<td><h3 id="EventDetails.test_case_started" class="add-link hide-from-toc">3</h3></td>
            <td><code>test_case_started</code></td>
            <td>
                <code><a class='link' href='#TestCaseStartedEventDetails'>TestCaseStartedEventDetails</a></code>
            </td>
            <td><p>A test case started execution. Only one <code>test_case_started</code> event is produced for a given test case,
and it always precedes the <code>test_case_stopped</code> event for that test case.
<code>test_case_artifact_generated</code> events for the test case may occur before this event.</p>
</td>
        </tr>
        <tr id="EventDetails.test_case_artifact_generated">
<td><h3 id="EventDetails.test_case_artifact_generated" class="add-link hide-from-toc">4</h3></td>
            <td><code>test_case_artifact_generated</code></td>
            <td>
                <code><a class='link' href='#TestCaseArtifactGeneratedEventDetails'>TestCaseArtifactGeneratedEventDetails</a></code>
            </td>
            <td><p>Artifact from a test case. Note that <code>test_case_artifact_generated</code> events for a given test
case may occur before <code>test_case_started</code> and after <code>test_case_stopped</code>.</p>
</td>
        </tr>
        <tr id="EventDetails.test_case_stopped">
<td><h3 id="EventDetails.test_case_stopped" class="add-link hide-from-toc">5</h3></td>
            <td><code>test_case_stopped</code></td>
            <td>
                <code><a class='link' href='#TestCaseStoppedEventDetails'>TestCaseStoppedEventDetails</a></code>
            </td>
            <td><p>A test case stopped executing. This event includes the resulting <code>TestCaseResult</code> of the test case.
<code>test_case_artifact_generated</code> events for the case may occur after this event.</p>
</td>
        </tr>
        <tr id="EventDetails.test_case_finished">
<td><h3 id="EventDetails.test_case_finished" class="add-link hide-from-toc">6</h3></td>
            <td><code>test_case_finished</code></td>
            <td>
                <code><a class='link' href='#TestCaseFinishedEventDetails'>TestCaseFinishedEventDetails</a></code>
            </td>
            <td><p>A test case has finished and all artifact events have been dispatched to the client. This
is always the last event for a given test case.</p>
</td>
        </tr>
        <tr id="EventDetails.suite_artifact_generated">
<td><h3 id="EventDetails.suite_artifact_generated" class="add-link hide-from-toc">7</h3></td>
            <td><code>suite_artifact_generated</code></td>
            <td>
                <code><a class='link' href='#SuiteArtifactGeneratedEventDetails'>SuiteArtifactGeneratedEventDetails</a></code>
            </td>
            <td><p>Artifact pertaining to the entire suite.</p>
</td>
        </tr>
        <tr id="EventDetails.suite_stopped">
<td><h3 id="EventDetails.suite_stopped" class="add-link hide-from-toc">8</h3></td>
            <td><code>suite_stopped</code></td>
            <td>
                <code><a class='link' href='#SuiteStoppedEventDetails'>SuiteStoppedEventDetails</a></code>
            </td>
            <td><p>Suite run stopped executing. This event includes the resulting <code>SuiteResult</code> of the suite.
<code>suite_artifact_generated</code> events may occur after this event.</p>
</td>
        </tr>
</table>

### LogsIterator [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#LogsIterator data-text="LogsIterator"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=534)*
<p>Holds the server end of an iterator over the isolated logs of a test.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="LogsIterator.batch">
<td><h3 id="LogsIterator.batch" class="add-link hide-from-toc">2</h3></td>
            <td><code>batch</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#BatchIterator'>BatchIterator</a></code>
            </td>
            <td><p>Server end of the iterator, when this protocol is used by Fuchsia clients.</p>
</td>
        </tr>
        <tr id="LogsIterator.stream">
<td><h3 id="LogsIterator.stream" class="add-link hide-from-toc">3</h3></td>
            <td><code>stream</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Server end of the iterator, when this protocol is used by host-side clients.
This uses the protocol specified in fuchsia.diagnostics.host.ArchiveReader.</p>
</td>
        </tr>
</table>

### Query_EnumerateInRealm_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Query_EnumerateInRealm_Result data-text="Query_EnumerateInRealm_Result"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=577)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Query_EnumerateInRealm_Result.response">
<td><h3 id="Query_EnumerateInRealm_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Query_EnumerateInRealm_Response'>Query_EnumerateInRealm_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Query_EnumerateInRealm_Result.err">
<td><h3 id="Query_EnumerateInRealm_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LaunchError'>LaunchError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Query_Enumerate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Query_Enumerate_Result data-text="Query_Enumerate_Result"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=563)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Query_Enumerate_Result.response">
<td><h3 id="Query_Enumerate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Query_Enumerate_Response'>Query_Enumerate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Query_Enumerate_Result.err">
<td><h3 id="Query_Enumerate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LaunchError'>LaunchError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RunEventPayload [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RunEventPayload data-text="RunEventPayload"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=762)*
<p>Various events for run execution. The first event for a test run will
always be <code>run_started</code>. <code>run_stopped</code> fires when the test run stops
and will always fire after <code>run_started</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RunEventPayload.run_started">
<td><h3 id="RunEventPayload.run_started" class="add-link hide-from-toc">1</h3></td>
            <td><code>run_started</code></td>
            <td>
                <code><a class='link' href='#RunStarted'>RunStarted</a></code>
            </td>
            <td><p>The test run started execution.</p>
</td>
        </tr>
        <tr id="RunEventPayload.run_stopped">
<td><h3 id="RunEventPayload.run_stopped" class="add-link hide-from-toc">2</h3></td>
            <td><code>run_stopped</code></td>
            <td>
                <code><a class='link' href='#RunStopped'>RunStopped</a></code>
            </td>
            <td><p>The test run stopped executing.</p>
</td>
        </tr>
        <tr id="RunEventPayload.artifact">
<td><h3 id="RunEventPayload.artifact" class="add-link hide-from-toc">3</h3></td>
            <td><code>artifact</code></td>
            <td>
                <code><a class='link' href='#Artifact'>Artifact</a></code>
            </td>
            <td><p>The test run produced an artifact.</p>
</td>
        </tr>
</table>

### SuiteController_GetEvents_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SuiteController_GetEvents_Result data-text="SuiteController_GetEvents_Result"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=236)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SuiteController_GetEvents_Result.response">
<td><h3 id="SuiteController_GetEvents_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SuiteController_GetEvents_Response'>SuiteController_GetEvents_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SuiteController_GetEvents_Result.err">
<td><h3 id="SuiteController_GetEvents_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LaunchError'>LaunchError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SuiteController_GetEvents_Result.framework_err">
<td><h3 id="SuiteController_GetEvents_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SuiteController_WatchEvents_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SuiteController_WatchEvents_Result data-text="SuiteController_WatchEvents_Result"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=228)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SuiteController_WatchEvents_Result.response">
<td><h3 id="SuiteController_WatchEvents_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SuiteController_WatchEvents_Response'>SuiteController_WatchEvents_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SuiteController_WatchEvents_Result.err">
<td><h3 id="SuiteController_WatchEvents_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LaunchError'>LaunchError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SuiteEventPayload [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SuiteEventPayload data-text="SuiteEventPayload"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=807)*
<p>Various events for test execution.</p>
<p>First event for a test case will always be <code>case_found</code> and last will be
<code>case_finished</code>. Events <code>case_started</code> and <code>case_artifact</code> can come in any
order. There can be some <code>case_artifact</code> between <code>case_stopped</code> and
<code>case_finished</code>. <code>suite_stopped</code> event will always fire when the whole
suite has finished executing. Note <code>suite_artifact</code> may fire at any time.
In the case where the client completely drains all events for a suite,
<code>case_stopped</code> and <code>case_finished</code> will be reported for all found test
cases, even if the test component fails to report a result.
In the case a test is hung, GetEvents will hang and not complete, unless
a timeout has been specified in RunOptions.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SuiteEventPayload.case_found">
<td><h3 id="SuiteEventPayload.case_found" class="add-link hide-from-toc">1</h3></td>
            <td><code>case_found</code></td>
            <td>
                <code><a class='link' href='#CaseFound'>CaseFound</a></code>
            </td>
            <td><p>A case was found.</p>
</td>
        </tr>
        <tr id="SuiteEventPayload.case_started">
<td><h3 id="SuiteEventPayload.case_started" class="add-link hide-from-toc">2</h3></td>
            <td><code>case_started</code></td>
            <td>
                <code><a class='link' href='#CaseStarted'>CaseStarted</a></code>
            </td>
            <td><p>A case started execution</p>
</td>
        </tr>
        <tr id="SuiteEventPayload.case_stopped">
<td><h3 id="SuiteEventPayload.case_stopped" class="add-link hide-from-toc">3</h3></td>
            <td><code>case_stopped</code></td>
            <td>
                <code><a class='link' href='#CaseStopped'>CaseStopped</a></code>
            </td>
            <td><p>A case stopped executing, includes the pass/fail/skipped result of
the case. The client might still get artifacts pertaining to this test
after this event.</p>
</td>
        </tr>
        <tr id="SuiteEventPayload.case_finished">
<td><h3 id="SuiteEventPayload.case_finished" class="add-link hide-from-toc">4</h3></td>
            <td><code>case_finished</code></td>
            <td>
                <code><a class='link' href='#CaseFinished'>CaseFinished</a></code>
            </td>
            <td><p>A case has finished and all artifact events have been dispatched to the
client.</p>
</td>
        </tr>
        <tr id="SuiteEventPayload.case_artifact">
<td><h3 id="SuiteEventPayload.case_artifact" class="add-link hide-from-toc">5</h3></td>
            <td><code>case_artifact</code></td>
            <td>
                <code><a class='link' href='#CaseArtifact'>CaseArtifact</a></code>
            </td>
            <td><p>Artifact from a case</p>
</td>
        </tr>
        <tr id="SuiteEventPayload.suite_artifact">
<td><h3 id="SuiteEventPayload.suite_artifact" class="add-link hide-from-toc">6</h3></td>
            <td><code>suite_artifact</code></td>
            <td>
                <code><a class='link' href='#SuiteArtifact'>SuiteArtifact</a></code>
            </td>
            <td><p>Artifact from a suite.</p>
</td>
        </tr>
        <tr id="SuiteEventPayload.suite_started">
<td><h3 id="SuiteEventPayload.suite_started" class="add-link hide-from-toc">7</h3></td>
            <td><code>suite_started</code></td>
            <td>
                <code><a class='link' href='#SuiteStarted'>SuiteStarted</a></code>
            </td>
            <td><p>Suite started execution</p>
</td>
        </tr>
        <tr id="SuiteEventPayload.suite_stopped">
<td><h3 id="SuiteEventPayload.suite_stopped" class="add-link hide-from-toc">8</h3></td>
            <td><code>suite_stopped</code></td>
            <td>
                <code><a class='link' href='#SuiteStopped'>SuiteStopped</a></code>
            </td>
            <td><p>Suite run stopped executing, includes the result of the suite. The
client might still get artifacts pertaining to this suite after this
event.</p>
</td>
        </tr>
</table>

### Syslog [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Syslog data-text="Syslog"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=441)*
<p>Delivery method for syslog.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Syslog.batch">
<td><h3 id="Syslog.batch" class="add-link hide-from-toc">2</h3></td>
            <td><code>batch</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#BatchIterator'>BatchIterator</a></code>
            </td>
            <td><p>Client end of the iterator used by Fuchsia clients.</p>
</td>
        </tr>
        <tr id="Syslog.stream">
<td><h3 id="Syslog.stream" class="add-link hide-from-toc">3</h3></td>
            <td><code>stream</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>Consumer end of the socket used by host-side clients.</p>
</td>
        </tr>
</table>

### TestCaseEnumerator_Enumerate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TestCaseEnumerator_Enumerate_Result data-text="TestCaseEnumerator_Enumerate_Result"}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=59)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TestCaseEnumerator_Enumerate_Result.response">
<td><h3 id="TestCaseEnumerator_Enumerate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestCaseEnumerator_Enumerate_Response'>TestCaseEnumerator_Enumerate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TestCaseEnumerator_Enumerate_Result.err">
<td><h3 id="TestCaseEnumerator_Enumerate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LaunchError'>LaunchError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TestCaseEnumerator_Enumerate_Result.framework_err">
<td><h3 id="TestCaseEnumerator_Enumerate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="MAX_ARGUMENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=25">MAX_ARGUMENTS</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#MAX_PATH_LENGTH'>MAX_PATH_LENGTH</a></code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="MAX_ARGUMENT_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=22">MAX_ARGUMENT_LENGTH</a></td>
                <td>
                    <code>16384</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="MAX_DEBUG_DATAS_PER_GET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=43">MAX_DEBUG_DATAS_PER_GET</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="MAX_EVENTS_PER_WATCH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=40">MAX_EVENTS_PER_WATCH</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="MAX_FILTERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=31">MAX_FILTERS</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="MAX_FILTER_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=28">MAX_FILTER_LENGTH</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#MAX_MONIKER_LENGTH'>MAX_MONIKER_LENGTH</a></code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="MAX_OFFERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=34">MAX_OFFERS</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="MAX_TEST_CASES_PER_GET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=16">MAX_TEST_CASES_PER_GET</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="MAX_TEST_COLLECTION_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=37">MAX_TEST_COLLECTION_NAME_LENGTH</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CaseName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=599">CaseName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='../fuchsia.test/'>fuchsia.test</a>/<a class='link' href='../fuchsia.test/#MAX_TEST_NAME'>MAX_TEST_NAME</a></code>]</td>
            <td><p>Human-readable name for a test case.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 20</span></div>
</td>
        </tr>
        <tr id="TestCaseId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=374">TestCaseId</a></td>
            <td>
                <code>uint32</code></td>
            <td><p>Test case identifier. Unique in a suite run.</p>
</td>
        </tr>
        <tr id="TestCaseName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=88">TestCaseName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='../fuchsia.test/'>fuchsia.test</a>/<a class='link' href='../fuchsia.test/#MAX_TEST_NAME'>MAX_TEST_NAME</a></code>]</td>
            <td><p>Human-readable name for a test case.</p>
</td>
        </tr>
</table>
