[TOC]

# fuchsia.test


## **PROTOCOLS**

## RunListener {#RunListener}
*Defined in [fuchsia.test/suite.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.test/suite.fidl#65)*

<p>Listens to updates from test runs.</p>

### OnTestCaseStarted {#OnTestCaseStarted}

<p>Indicates that an individual test case has started execution.
Provides the primary log stream used by this test case.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
        </tr><tr>
            <td><code>primary_log</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>



### OnTestCaseFinished {#OnTestCaseFinished}

<p>Indicates that an invididual test case has completed and outcome is
available.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
        </tr><tr>
            <td><code>outcome</code></td>
            <td>
                <code><a class='link' href='#Outcome'>Outcome</a></code>
            </td>
        </tr></table>



## Suite {#Suite}
*Defined in [fuchsia.test/suite.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.test/suite.fidl#76)*


### GetTests {#GetTests}

<p>Enumerate the test cases available in this test suite.</p>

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

### Run {#Run}

<p>Run the specified test cases. Results are returned over the results
channel. The Suite is expected to execute tests one at a time in the order
specified. Closing |run_listener| marks end of this call.</p>

#### Request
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





## **STRUCTS**



## **ENUMS**

### Status {#Status}
Type: <code>uint32</code>

*Defined in [fuchsia.test/suite.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.test/suite.fidl#18)*

<p>Represents success, failure, or other possible conditions following a test invocation.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>PASSED</code></td>
            <td><code>1</code></td>
            <td><p>The test passed.</p>
</td>
        </tr><tr>
            <td><code>FAILED</code></td>
            <td><code>2</code></td>
            <td><p>The test failed.</p>
</td>
        </tr><tr>
            <td><code>SKIPPED</code></td>
            <td><code>3</code></td>
            <td><p>The test was skipped.
A skipped outcome typically indicates that no attempt was made to run
the test.</p>
<p>Examples:
The test was disabled by the developer.
A precondition for running the test was not satisfied.</p>
</td>
        </tr><tr>
            <td><code>INCONCLUSIVE</code></td>
            <td><code>4</code></td>
            <td><p>The test was inconclusive.
An inconclusive outcome typically indicates a problem that is unrelated
to the subject under test.</p>
<p>Examples:
The test could not accurately determine whether the intended
behavior was actually observed.
The test was canceled prior to completion.
The test infrastructure needed to run the test was not available.
An unknown error occurred while attempting to run the test.</p>
</td>
        </tr></table>



## **TABLES**

### Case {#Case}


*Defined in [fuchsia.test/suite.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.test/suite.fidl#11)*

<p>Describes a single test case.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
            <td><p>Uniquely identifies a test case within a test suite.
This member is required.</p>
</td>
        </tr></table>

### Invocation {#Invocation}


*Defined in [fuchsia.test/suite.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.test/suite.fidl#48)*

<p>Specification of a test to run.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#Name'>Name</a></code>
            </td>
            <td><p>Uniquely identifies a test case within a test suite.
This member is required.</p>
</td>
        </tr></table>

### RunOptions {#RunOptions}


*Defined in [fuchsia.test/suite.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.test/suite.fidl#55)*

<p>Optional additional instructions for running test cases.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### Outcome {#Outcome}


*Defined in [fuchsia.test/suite.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.test/suite.fidl#59)*

<p>Results of invoking a single test case.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td><p>This member is required.</p>
</td>
        </tr></table>











## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Name">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.test/suite.fidl#8">Name</a></td>
            <td>
                <code>string</code></td>
            <td><p>Human-readable name for a test case.</p>
</td>
        </tr></table>

