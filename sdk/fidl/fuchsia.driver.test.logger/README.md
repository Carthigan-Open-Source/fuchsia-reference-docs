<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.driver.test.logger



## **PROTOCOLS**

## Logger {#Logger}
*Defined in [fuchsia.driver.test.logger/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test.logger/logger.fidl;l=21)*



### LogMessage {#Logger.LogMessage}

<p>Logs a message from the driver unit test.</p>


#### Request {#Logger.LogMessage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>msg</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>



### LogTestCase {#Logger.LogTestCase}

<p>Logs the results of a test case.</p>


#### Request {#Logger.LogTestCase_Request}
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

### TestCaseResult  {#TestCaseResult data-text="TestCaseResult"}
*Defined in [fuchsia.driver.test.logger/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test.logger/logger.fidl;l=11)*

<p>Contains the counts of test results within the test case.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestCaseResult.passed">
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test.logger/logger.fidl;l=6">LOG_MESSAGE_MAX</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="TEST_CASE_NAME_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test.logger/logger.fidl;l=7">TEST_CASE_NAME_MAX</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



