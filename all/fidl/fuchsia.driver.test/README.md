[TOC]

# fuchsia.driver.test


## **PROTOCOLS**

## Logger {#Logger}
*Defined in [fuchsia.driver.test/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.driver.test/logger.fidl;l=22)*


### LogMessage {#fuchsia.driver.test/Logger.LogMessage}

<p>Logs a message from the driver unit test.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>msg</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>



### LogTestCase {#fuchsia.driver.test/Logger.LogTestCase}

<p>Logs the results of a test case.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestCaseResult'>TestCaseResult</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### TestCaseResult {#TestCaseResult}
*Defined in [fuchsia.driver.test/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.driver.test/logger.fidl;l=12)*

<p>Contains the counts of test results within the test case.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestCaseResult.passed">
            <td><code>passed</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of tests that passed.</p>
</td>
            <td>No default</td>
        </tr><tr id="TestCaseResult.failed">
            <td><code>failed</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of tests that failed.</p>
</td>
            <td>No default</td>
        </tr><tr id="TestCaseResult.skipped">
            <td><code>skipped</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of tests that were skipped.</p>
</td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="LOG_MESSAGE_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.driver.test/logger.fidl;l=7">LOG_MESSAGE_MAX</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="TEST_CASE_NAME_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.driver.test/logger.fidl;l=8">TEST_CASE_NAME_MAX</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



