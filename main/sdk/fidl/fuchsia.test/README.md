<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.test

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## CaseIterator {#CaseIterator}
*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=130)*
<p>Iterator for listing available test cases.</p>


### GetNext {#CaseIterator.GetNext}

<p>Returns the next batch of test cases.</p>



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

## CaseListener {#CaseListener}
*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=99)*
<p>Listens to updates from an individual test case run.</p>


### Finished {#CaseListener.Finished}

<p>Indicates that an individual test case has completed and result is
available.</p>



#### Request {#CaseListener.Finished_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Result'>Result</a></code>
            </td>
        </tr>
</table>


## RunListener {#RunListener}
*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=117)*
<p>Listens to updates from test runs.</p>


### OnFinished {#RunListener.OnFinished}

<p>Indicates that the last test case that started has finished, and no more test cases will start.</p>



#### Request {#RunListener.OnFinished_Request}

&lt;EMPTY&gt;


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
        </tr>
        <tr>
            <td><code>std_handles</code></td>
            <td>
                <code><a class='link' href='#StdHandles'>StdHandles</a></code>
            </td>
        </tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#CaseListener'>CaseListener</a>&gt;</code>
            </td>
        </tr>
</table>


## Suite {#Suite}
*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=138)*


### GetTests {#Suite.GetTests}

<p>Enumerate the test cases available in this test suite.</p>



#### Request {#Suite.GetTests_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#CaseIterator'>CaseIterator</a>&gt;</code>
            </td>
        </tr>
</table>


### Run {#Suite.Run}

<p>Run the specified test cases. Results are returned over the results
channel.</p>
<p><code>tests</code> may contain duplicate elements, in which case the same test is
run multiple times as indicated.
Closing <code>listener</code> marks the end of this call.</p>



#### Request {#Suite.Run_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>tests</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Invocation'>Invocation</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#RunOptions'>RunOptions</a></code>
            </td>
        </tr>
        <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#RunListener'>RunListener</a></code>
            </td>
        </tr>
</table>




## **ENUMS**

### Status [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Status data-text="Status"}
Type: <code>uint32</code>

*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=41)*
<p>Represents success, failure, or other possible conditions following a test invocation.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Status.PASSED">
<td><h3 id="Status.PASSED" class="add-link hide-from-toc">PASSED</h3></td>
            <td><code>1</code></td>
            <td><p>The test passed.</p>
</td>
        </tr>
        <tr id="Status.FAILED">
<td><h3 id="Status.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>2</code></td>
            <td><p>The test failed.</p>
</td>
        </tr>
        <tr id="Status.SKIPPED">
<td><h3 id="Status.SKIPPED" class="add-link hide-from-toc">SKIPPED</h3></td>
            <td><code>3</code></td>
            <td><p>The test was skipped.
A skipped status typically indicates that no attempt was made to run
the test.</p>
<p>Examples:
The test was disabled by the developer.
A precondition for running the test was not satisfied.</p>
</td>
        </tr>
</table>


## **TABLES**

### Case  {#Case data-text="Case"}


*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=30)*
<p>Describes a single test case.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Case.name">
<td><h3 id="Case.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
            <td><p>Uniquely identifies a test case within a test suite.
This member is required.</p>
</td>
        </tr>
        <tr id="Case.enabled">
<td><h3 id="Case.enabled" class="add-link hide-from-toc">2</h3></td>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the test is enabled or disabled (marked ignored/skipped) by the developer.
If the member is omitted, the test is assumed to be enabled.</p>
</td>
        </tr>
</table>

### Invocation  {#Invocation data-text="Invocation"}


*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=59)*
<p>Specification of a test to run.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Invocation.name">
<td><h3 id="Invocation.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
            <td><p>Uniquely identifies a test case within a test suite.
This member is required.</p>
</td>
        </tr>
        <tr id="Invocation.tag">
<td><h3 id="Invocation.tag" class="add-link hide-from-toc">2</h3></td>
            <td><code>tag</code></td>
            <td>
                <code><a class='link' href='#Tag'>Tag</a></code>
            </td>
            <td><p>Optional tag, arbitrarily specified by clients of <code>Suite</code>.
This field is not used by Suite protocol, but passed
back as is by <code>OnTestCaseStarted</code>.</p>
</td>
        </tr>
</table>

### Result  {#Result data-text="Result"}


*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=93)*
<p>Result of invoking a single test case.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Result.status">
<td><h3 id="Result.status" class="add-link hide-from-toc">1</h3></td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td><p>This member is required.</p>
</td>
        </tr>
</table>

### RunOptions  {#RunOptions data-text="RunOptions"}


*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=71)*
<p>Optional additional instructions for running test cases.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RunOptions.include_disabled_tests">
<td><h3 id="RunOptions.include_disabled_tests" class="add-link hide-from-toc">1</h3></td>
            <td><code>include_disabled_tests</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, test cases that have been disabled by the test author will nonetheless be
executed.</p>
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
            <td><p>Optional arguments to pass to the test.</p>
</td>
        </tr>
        <tr id="RunOptions.break_on_failure">
<td><h3 id="RunOptions.break_on_failure" class="add-link hide-from-toc">4</h3></td>
            <td><code>break_on_failure</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicate to the test runner that the suite should be halted if a failure
is encountered if possible to allow a debugger to attach. Runners may
ignore this flag if they do not support optionally halting a running
suite.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### StdHandles [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StdHandles data-text="StdHandles"}


*Defined in [fuchsia.test/suite.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=108)*
<p>Standard out/err handles from test case.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StdHandles.out">
<td><h3 id="StdHandles.out" class="add-link hide-from-toc">1</h3></td>
            <td><code>out</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>stdout handle.</p>
</td>
        </tr>
        <tr id="StdHandles.err">
<td><h3 id="StdHandles.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>stderr handle.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_TEST_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=11">MAX_TEST_NAME</a></td>
                <td>
                    <code>2048</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Max length in bytes of a name used in test case or tag.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=19">Name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_TEST_NAME'>MAX_TEST_NAME</a></code>]</td>
            <td><p>Human-readable name for a test case.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>
</td>
        </tr>
        <tr id="Tag">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.test/suite.fidl;l=27">Tag</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_TEST_NAME'>MAX_TEST_NAME</a></code>]</td>
            <td><p>Optional unique tag to identify Invocation.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>
</td>
        </tr>
</table>
