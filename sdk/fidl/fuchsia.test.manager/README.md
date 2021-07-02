[TOC]

# fuchsia.test.manager


## **PROTOCOLS**

## CaseIterator {#CaseIterator}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=52)*

<p>Iterator for listing available test cases.</p>

### GetNext {#CaseIterator.GetNext}

<p>Returns the next batch of test cases. 
Empty vector if no more test cases.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cases</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Case'>Case</a>&gt;</code>
            </td>
        </tr></table>

## Query {#Query}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=60)*


### Enumerate {#Query.Enumerate}

<p>Enumerates test cases.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr><tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#CaseIterator'>CaseIterator</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Query_Enumerate_Result'>Query_Enumerate_Result</a></code>
            </td>
        </tr></table>

## RunBuilder {#RunBuilder}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=68)*

<p>This is the entry point of running test suites. A test &quot;run&quot; consists of
multiple test &quot;suites&quot; which consists of running multiple &quot;test cases&quot;.</p>

### AddSuite {#RunBuilder.AddSuite}

<p>Add a suite to this run. A suite is a component that implements
<code>fuchsia.test.Suite</code>. Implementors of this API will talk to test suites
using &quot;Suite&quot; protocol and return results using <code>controller</code>. The
controller is also used to control the execution of the test suite.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#RunOptions'>RunOptions</a></code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#SuiteController'>SuiteController</a>&gt;</code>
            </td>
        </tr></table>



### Build {#RunBuilder.Build}

<p>Build and schedule the run.</p>
<p>This runs all suites added with their respective filters and closes the
channel once it is done.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RunController'>RunController</a>&gt;</code>
            </td>
        </tr></table>



## RunController {#RunController}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=123)*

<p>The server end will disconnect after all the suite runs have finished and
the events are drained.
If the client disconnects, the tests will be terminated immediately and all
results discarded.</p>

### GetEvents {#RunController.GetEvents}

<p>Iterator over events for the run. This method is a hanging get; it
returns an empty vector only when there will be no further events
(the run completed).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RunEvent'>RunEvent</a>&gt;</code>
            </td>
        </tr></table>

### Kill {#RunController.Kill}

<p>Immediately terminate the run. RunController will disconnect after all
resources are released. This method will terminate tests even if they
are in progress.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Stop {#RunController.Stop}

<p>Stop the run gracefully. RunController will disconnect after all
resources are released and all the events in this controller are drained.
This method is used to allow the run to complete tests that are in progress,
but will prevent starting new tests.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## SuiteController {#SuiteController}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=168)*

<p>The server end will disconnect after all the suite run has finished and
all events are drained. If the client disconnects, the suite will be
terminated immediately and all results discarded.</p>

### GetEvents {#SuiteController.GetEvents}

<p>Iterator over events for the run. This method is a hanging get; it
returns an empty vector only when there will be no further events
(the run completed).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#SuiteController_GetEvents_Result'>SuiteController_GetEvents_Result</a></code>
            </td>
        </tr></table>

### Kill {#SuiteController.Kill}

<p>Immediately terminate the run. SuiteController will disconnect after
all resources are released. This method will terminate tests even if
they are in progress.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Stop {#SuiteController.Stop}

<p>Stop the suite run gracefully. SuiteController will disconnect after
all resources are released and all the events in this controller are drained.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>





## **STRUCTS**

### CaseArtifact {#CaseArtifact}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=322)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CaseArtifact.identifier">
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CaseArtifact.artifact">
            <td><code>artifact</code></td>
            <td>
                <code><a class='link' href='#Artifact'>Artifact</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CaseFinished {#CaseFinished}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=290)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CaseFinished.identifier">
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CaseFound {#CaseFound}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=231)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CaseFound.test_case_name">
            <td><code>test_case_name</code></td>
            <td>
                <code><a class='link' href='#CaseName'>CaseName</a></code>
            </td>
            <td><p>Name of this test case.</p>
</td>
            <td>No default</td>
        </tr><tr id="CaseFound.identifier">
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td><p>Used to identify this test case in subsequent payloads</p>
</td>
            <td>No default</td>
        </tr>
</table>

### CaseStarted {#CaseStarted}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=239)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CaseStarted.identifier">
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CaseStopped {#CaseStopped}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=285)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CaseStopped.identifier">
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='#TestCaseId'>TestCaseId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CaseStopped.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#CaseStatus'>CaseStatus</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Query_Enumerate_Response {#Query_Enumerate_Response}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=62)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RunStarted {#RunStarted}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=157)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RunStopped {#RunStopped}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=160)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Stderr {#Stderr}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=311)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Stderr.socket">
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Stdout {#Stdout}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=307)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Stdout.socket">
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SuiteArtifact {#SuiteArtifact}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=327)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SuiteArtifact.artifact">
            <td><code>artifact</code></td>
            <td>
                <code><a class='link' href='#Artifact'>Artifact</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SuiteController_GetEvents_Response {#SuiteController_GetEvents_Response}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=181)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SuiteController_GetEvents_Response.events">
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SuiteEvent'>SuiteEvent</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SuiteStarted {#SuiteStarted}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=294)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### SuiteStopped {#SuiteStopped}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=297)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SuiteStopped.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#SuiteStatus'>SuiteStatus</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### CaseStatus {#CaseStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=244)*

<p>Represent status of a test case run execution.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CaseStatus.PASSED">
            <td><code>PASSED</code></td>
            <td><code>0</code></td>
            <td><p>The test case passed.</p>
</td>
        </tr><tr id="CaseStatus.FAILED">
            <td><code>FAILED</code></td>
            <td><code>1</code></td>
            <td><p>Test case failed.</p>
</td>
        </tr><tr id="CaseStatus.TIMED_OUT">
            <td><code>TIMED_OUT</code></td>
            <td><code>2</code></td>
            <td><p>Test case timed out.</p>
</td>
        </tr><tr id="CaseStatus.SKIPPED">
            <td><code>SKIPPED</code></td>
            <td><code>3</code></td>
            <td><p>Test case was skipped.</p>
</td>
        </tr><tr id="CaseStatus.ERROR">
            <td><code>ERROR</code></td>
            <td><code>4</code></td>
            <td><p>Suite implementation did not return status.</p>
</td>
        </tr></table>

### LaunchError {#LaunchError}
Type: <code>uint32</code>

*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=21)*

<p>Error for <code>LaunchSuite</code> call.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LaunchError.RESOURCE_UNAVAILABLE">
            <td><code>RESOURCE_UNAVAILABLE</code></td>
            <td><code>1</code></td>
            <td><p>There were insufficient resources to perform the operation.</p>
</td>
        </tr><tr id="LaunchError.INSTANCE_CANNOT_RESOLVE">
            <td><code>INSTANCE_CANNOT_RESOLVE</code></td>
            <td><code>2</code></td>
            <td><p>Cannot resolve <code>test_url</code>.</p>
</td>
        </tr><tr id="LaunchError.INVALID_ARGS">
            <td><code>INVALID_ARGS</code></td>
            <td><code>3</code></td>
            <td><p>Invalid argument(s) passed.</p>
</td>
        </tr><tr id="LaunchError.FAILED_TO_CONNECT_TO_TEST_SUITE">
            <td><code>FAILED_TO_CONNECT_TO_TEST_SUITE</code></td>
            <td><code>4</code></td>
            <td><p>Failed to connect to the <code>fuchsia.test.TestSuite</code> that the test should
expose.</p>
</td>
        </tr><tr id="LaunchError.CASE_ENUMERATION">
            <td><code>CASE_ENUMERATION</code></td>
            <td><code>5</code></td>
            <td><p>Failed to enumerate tests.</p>
</td>
        </tr><tr id="LaunchError.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>6</code></td>
            <td><p>Some internal error occured. Something wrong with test manager setup.
Check logs and report bug.</p>
</td>
        </tr></table>

### LogsIteratorOption {#LogsIteratorOption}
Type: <code>uint32</code>

*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=113)*

<p>Option which specifies which kind of iterator the client supports</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LogsIteratorOption.BATCH_ITERATOR">
            <td><code>BATCH_ITERATOR</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="LogsIteratorOption.ARCHIVE_ITERATOR">
            <td><code>ARCHIVE_ITERATOR</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### SuiteStatus {#SuiteStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=265)*

<p>Represents status of a suite run. This ordering is the explicit ordering of
preference, from lowest priority to highest priority.
for example, if all Cases PASSED except one that FAILED, the status for the
whole suite will be FAILED.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SuiteStatus.PASSED">
            <td><code>PASSED</code></td>
            <td><code>0</code></td>
            <td><p>All tests cases passed/skipped.</p>
</td>
        </tr><tr id="SuiteStatus.FAILED">
            <td><code>FAILED</code></td>
            <td><code>1</code></td>
            <td><p>At least one test case in the suite failed.</p>
</td>
        </tr><tr id="SuiteStatus.DID_NOT_FINISH">
            <td><code>DID_NOT_FINISH</code></td>
            <td><code>3</code></td>
            <td><p>Suite implementation crashed or did not send <code>Finish</code> event.</p>
</td>
        </tr><tr id="SuiteStatus.TIMED_OUT">
            <td><code>TIMED_OUT</code></td>
            <td><code>4</code></td>
            <td><p>At least one test case in the suite timed out.</p>
</td>
        </tr><tr id="SuiteStatus.STOPPED">
            <td><code>STOPPED</code></td>
            <td><code>5</code></td>
            <td><p>The test suite was stopped.</p>
</td>
        </tr><tr id="SuiteStatus.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### Case {#Case}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=46)*

<p>Information about the enumerated test case.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Case.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#CaseName'>CaseName</a></code>
            </td>
            <td><p>Name of the test case.</p>
</td>
        </tr></table>

### RunEvent {#RunEvent}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=141)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RunEvent.timestamp">
            <td>1</td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td></td>
        </tr><tr id="RunEvent.payload">
            <td>2</td>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RunEventPayload'>RunEventPayload</a></code>
            </td>
            <td></td>
        </tr></table>

### RunOptions {#RunOptions}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=83)*

<p>Optional additional instructions for executing a test suite.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RunOptions.run_disabled_tests">
            <td>1</td>
            <td><code>run_disabled_tests</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, test cases that have been disabled by the test author
will nonetheless be executed. Defaults to false.</p>
</td>
        </tr><tr id="RunOptions.parallel">
            <td>2</td>
            <td><code>parallel</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Defines maximum number of test cases to run simultaneously.
If unspecified, the default behavior is chosen by the <code>Suite</code>
implementation.</p>
</td>
        </tr><tr id="RunOptions.arguments">
            <td>3</td>
            <td><code>arguments</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>Optional arguments to pass to the test.
Test runners will decide how to pass these arguments to tests.</p>
</td>
        </tr><tr id="RunOptions.timeout">
            <td>4</td>
            <td><code>timeout</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Timeout in seconds for the entire suite.</p>
</td>
        </tr><tr id="RunOptions.case_filters_to_run">
            <td>5</td>
            <td><code>case_filters_to_run</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>glob case filter. This filter will match based on glob pattern
[https://en.wikipedia.org/wiki/Glob_(programming)].
All the filters are ORed. If passed in, only tests matching these
filters would be executed. If not specified then all test cases will
be admitted which is equivalent to specifying [ &quot;*&quot; ]</p>
</td>
        </tr><tr id="RunOptions.log_iterator">
            <td>6</td>
            <td><code>log_iterator</code></td>
            <td>
                <code><a class='link' href='#LogsIteratorOption'>LogsIteratorOption</a></code>
            </td>
            <td><p>Defines what kind of log iterator the client supports. Default value is
Batch iterator.</p>
</td>
        </tr></table>

### SuiteEvent {#SuiteEvent}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=184)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SuiteEvent.timestamp">
            <td>1</td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td></td>
        </tr><tr id="SuiteEvent.payload">
            <td>2</td>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SuiteEventPayload'>SuiteEventPayload</a></code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### Artifact {#Artifact}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=301)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Artifact.stdout">
            <td><code>stdout</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
        </tr><tr id="Artifact.stderr">
            <td><code>stderr</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
        </tr><tr id="Artifact.log">
            <td><code>log</code></td>
            <td>
                <code><a class='link' href='#Syslog'>Syslog</a></code>
            </td>
            <td></td>
        </tr></table>

### LogsIterator {#LogsIterator}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=13)*

<p>Holds the server end of an iterator over the isolated logs of a test.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LogsIterator.archive">
            <td><code>archive</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.developer.remotecontrol/'>fuchsia.developer.remotecontrol</a>/<a class='link' href='../fuchsia.developer.remotecontrol/#ArchiveIterator'>ArchiveIterator</a>&gt;</code>
            </td>
            <td><p>Server end of the iterator, when this protocol is used by host-side clients.</p>
</td>
        </tr><tr id="LogsIterator.batch">
            <td><code>batch</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#BatchIterator'>BatchIterator</a>&gt;</code>
            </td>
            <td><p>Server end of the iterator, when this protocol is used by Fuchsia clients.</p>
</td>
        </tr></table>

### Query_Enumerate_Result {#Query_Enumerate_Result}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=62)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Query_Enumerate_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Query_Enumerate_Response'>Query_Enumerate_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Query_Enumerate_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LaunchError'>LaunchError</a></code>
            </td>
            <td></td>
        </tr></table>

### RunEventPayload {#RunEventPayload}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=150)*

<p>Various events for run execution. The first event for a test run will
always be <code>run_started</code>. <code>run_stopped</code> fires when the test run stops
and will always fire after <code>run_started</code>.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RunEventPayload.run_started">
            <td><code>run_started</code></td>
            <td>
                <code><a class='link' href='#RunStarted'>RunStarted</a></code>
            </td>
            <td><p>The test run started execution.</p>
</td>
        </tr><tr id="RunEventPayload.run_stopped">
            <td><code>run_stopped</code></td>
            <td>
                <code><a class='link' href='#RunStopped'>RunStopped</a></code>
            </td>
            <td><p>The test run stopped executing.</p>
</td>
        </tr></table>

### SuiteController_GetEvents_Result {#SuiteController_GetEvents_Result}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=181)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SuiteController_GetEvents_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SuiteController_GetEvents_Response'>SuiteController_GetEvents_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="SuiteController_GetEvents_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LaunchError'>LaunchError</a></code>
            </td>
            <td></td>
        </tr></table>

### SuiteEventPayload {#SuiteEventPayload}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=197)*

<p>Various events for test execution.</p>
<p>First event for a test case will always be <code>case_found</code> and last will be
<code>case_finished</code>. Events <code>case_started</code> and <code>case_artifact</code> can come in any
order. There can be some <code>case_artifact</code> between <code>case_stopped</code> and
<code>case_finished</code>. <code>suite_stopped</code> event will always fire when the whole
suite has finished executing. Note <code>suite_artifact</code> may fire at any time.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SuiteEventPayload.case_found">
            <td><code>case_found</code></td>
            <td>
                <code><a class='link' href='#CaseFound'>CaseFound</a></code>
            </td>
            <td><p>A case was found.</p>
</td>
        </tr><tr id="SuiteEventPayload.case_started">
            <td><code>case_started</code></td>
            <td>
                <code><a class='link' href='#CaseStarted'>CaseStarted</a></code>
            </td>
            <td><p>A case started execution</p>
</td>
        </tr><tr id="SuiteEventPayload.case_stopped">
            <td><code>case_stopped</code></td>
            <td>
                <code><a class='link' href='#CaseStopped'>CaseStopped</a></code>
            </td>
            <td><p>A case stopped executing, includes the pass/fail/skipped result of
the case. The client might still get artifacts pertaining to this test
after this event.</p>
</td>
        </tr><tr id="SuiteEventPayload.case_finished">
            <td><code>case_finished</code></td>
            <td>
                <code><a class='link' href='#CaseFinished'>CaseFinished</a></code>
            </td>
            <td><p>A case has finished and all artifact events have been dispatched to the
client.</p>
</td>
        </tr><tr id="SuiteEventPayload.case_artifact">
            <td><code>case_artifact</code></td>
            <td>
                <code><a class='link' href='#CaseArtifact'>CaseArtifact</a></code>
            </td>
            <td><p>Artifact from a case</p>
</td>
        </tr><tr id="SuiteEventPayload.suite_artifact">
            <td><code>suite_artifact</code></td>
            <td>
                <code><a class='link' href='#SuiteArtifact'>SuiteArtifact</a></code>
            </td>
            <td><p>Artifact from a suite.</p>
</td>
        </tr><tr id="SuiteEventPayload.suite_started">
            <td><code>suite_started</code></td>
            <td>
                <code><a class='link' href='#SuiteStarted'>SuiteStarted</a></code>
            </td>
            <td><p>Suite started execution</p>
</td>
        </tr><tr id="SuiteEventPayload.suite_stopped">
            <td><code>suite_stopped</code></td>
            <td>
                <code><a class='link' href='#SuiteStopped'>SuiteStopped</a></code>
            </td>
            <td><p>Suite run stopped executing, includes the result of the suite. The
client might still get artifacts pertaining to this suite after this
event.</p>
</td>
        </tr></table>

### Syslog {#Syslog}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=315)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Syslog.archive">
            <td><code>archive</code></td>
            <td>
                <code><a class='link' href='../fuchsia.developer.remotecontrol/'>fuchsia.developer.remotecontrol</a>/<a class='link' href='../fuchsia.developer.remotecontrol/#ArchiveIterator'>ArchiveIterator</a></code>
            </td>
            <td><p>Client end of the iterator, when this protocol is used by host-side clients.</p>
</td>
        </tr><tr id="Syslog.batch">
            <td><code>batch</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#BatchIterator'>BatchIterator</a></code>
            </td>
            <td><p>Client end of the iterator, when this protocol is used by Fuchsia clients.</p>
</td>
        </tr></table>







## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CaseName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=43">CaseName</a></td>
            <td>
                <code>string</code>[<code>512</code>]</td>
            <td><p>Human-readable name for a test case.</p>
</td>
        </tr><tr id="TestCaseId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=229">TestCaseId</a></td>
            <td>
                <code>uint32</code></td>
            <td><p>Test case identifier. Unique in a suite run.</p>
</td>
        </tr></table>

