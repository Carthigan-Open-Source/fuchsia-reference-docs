<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.test



## **PROTOCOLS**

## CaseIterator {#CaseIterator}
*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=107)*

<p>Iterator for listing available test cases.</p>


### GetNext {#CaseIterator.GetNext}

<p>Returns the next batch of test cases.</p>


#### Request {#CaseIterator.GetNext_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CaseIterator.GetNext_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cases</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Case'>Case</a>&gt;</code>
            </td>
        </tr></table>

## CaseListener {#CaseListener}
*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=76)*

<p>Listens to updates from an individual test case run.</p>


### Finished {#CaseListener.Finished}

<p>Indicates that an invididual test case has completed and result is
available.</p>


#### Request {#CaseListener.Finished_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Result'>Result</a></code>
            </td>
        </tr></table>



## RunListener {#RunListener}
*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=94)*

<p>Listens to updates from test runs.</p>


### OnFinished {#RunListener.OnFinished}

<p>Indicates that the last test case that started has finished, and no more test cases will start.</p>


#### Request {#RunListener.OnFinished_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OnTestCaseStarted {#RunListener.OnTestCaseStarted}

<p>Indicates that an individual test invocation has started execution.</p>


#### Request {#RunListener.OnTestCaseStarted_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>invocation</code></td>
            <td>
                <code><a class='link' href='#Invocation'>Invocation</a></code>
            </td>
        </tr><tr>
            <td><code>std_handles</code></td>
            <td>
                <code><a class='link' href='#StdHandles'>StdHandles</a></code>
            </td>
        </tr><tr>
            <td><code>listener</code></td>
            <td>
                <code>request&lt;<a class='link' href='#CaseListener'>CaseListener</a>&gt;</code>
            </td>
        </tr></table>



## Suite {#Suite}
*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=115)*



### GetTests {#Suite.GetTests}

<p>Enumerate the test cases available in this test suite.</p>


#### Request {#Suite.GetTests_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#CaseIterator'>CaseIterator</a>&gt;</code>
            </td>
        </tr></table>



### Run {#Suite.Run}

<p>Run the specified test cases. Results are returned over the results
channel.</p>
<p><code>tests</code> may contain duplicate elements, in which case the same test is
run multiple times as indicated.
Closing <code>test_listener</code> marks the end of this call.</p>


#### Request {#Suite.Run_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>tests</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Invocation'>Invocation</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#RunOptions'>RunOptions</a></code>
            </td>
        </tr><tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#RunListener'>RunListener</a></code>
            </td>
        </tr></table>



## ThreadKoidReporter {#ThreadKoidReporter}
*Defined in [fuchsia.test/thread_koid_reporter.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/tests/crash_introspect/fidl/thread_koid_reporter.fidl;l=13)*

<p>Used by report_then_panic_on_start to report its thread koid before
crashing, so that anyone using fuchsia.sys2.CrashIntrospect will know what
thread koid to look for</p>


### ReportMyThreadKoid {#ThreadKoidReporter.ReportMyThreadKoid}

<p>Reports the koid for this component's thread</p>


#### Request {#ThreadKoidReporter.ReportMyThreadKoid_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>thread_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr></table>





## **STRUCTS**



## **ENUMS**

### Status [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Status}
Type: <code>uint32</code>

*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=25)*

<p>Represents success, failure, or other possible conditions following a test invocation.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Status.PASSED">
            <td><code>PASSED</code></td>
            <td><code>1</code></td>
            <td><p>The test passed.</p>

</td>
        </tr><tr id="Status.FAILED">
            <td><code>FAILED</code></td>
            <td><code>2</code></td>
            <td><p>The test failed.</p>

</td>
        </tr><tr id="Status.SKIPPED">
            <td><code>SKIPPED</code></td>
            <td><code>3</code></td>
            <td><p>The test was skipped.
A skipped status typically indicates that no attempt was made to run
the test.</p>
<p>Examples:
The test was disabled by the developer.
A precondition for running the test was not satisfied.</p>

</td>
        </tr></table>



## **TABLES**

### Case  {#Case data-text="Case"}


*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=15)*

<p>Describes a single test case.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Case.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
            <td><p>Uniquely identifies a test case within a test suite.
This member is required.</p>

</td>
        </tr><tr id="Case.enabled">
            <td>2</td>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the test is enabled or disabled (marked ignored/skipped) by the developer.
If the member is omitted, the test is assumed to be enabled.</p>

</td>
        </tr></table>

### Invocation  {#Invocation data-text="Invocation"}


*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=43)*

<p>Specification of a test to run.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Invocation.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
            <td><p>Uniquely identifies a test case within a test suite.
This member is required.</p>

</td>
        </tr><tr id="Invocation.tag">
            <td>2</td>
            <td><code>tag</code></td>
            <td>
                <code><a class='link' href='#Tag'>Tag</a></code>
            </td>
            <td><p>Optional tag, arbitrarily specified by clients of <code>Suite</code>.
This field is not used by Suite protocol, but passed
back as is by <code>OnTestCaseStarted</code>.</p>

</td>
        </tr></table>

### Result  {#Result data-text="Result"}


*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=70)*

<p>Result of invoking a single test case.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Result.status">
            <td>1</td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td><p>This member is required.</p>

</td>
        </tr></table>

### RunOptions  {#RunOptions data-text="RunOptions"}


*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=55)*

<p>Optional additional instructions for running test cases.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RunOptions.include_disabled_tests">
            <td>1</td>
            <td><code>include_disabled_tests</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, test cases that have been disabled by the test author will nonetheless be
executed.</p>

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
            <td><p>Optional arguments to pass to the test.</p>

</td>
        </tr></table>

### StdHandles [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StdHandles data-text="StdHandles"}


*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=85)*

<p>Standard out/err handles from test case.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="StdHandles.out">
            <td>1</td>
            <td><code>out</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>stdout handle.</p>

</td>
        </tr><tr id="StdHandles.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>stderr handle.</p>

</td>
        </tr></table>









## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=9">Name</a></td>
            <td>
                <code>string</code>[<code>512</code>]</td>
            <td><p>Human-readable name for a test case.</p>

</td>
        </tr><tr id="Tag">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=12">Tag</a></td>
            <td>
                <code>string</code>[<code>512</code>]</td>
            <td><p>Optional unique tag to identitfy Invocation.</p>

</td>
        </tr></table>

