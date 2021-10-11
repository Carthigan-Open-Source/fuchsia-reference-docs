<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.driver.test



## **PROTOCOLS**

## Logger {#Logger}
*Defined in [fuchsia.driver.test/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/logger.fidl;l=21)*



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



## Realm {#Realm}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=30)*

<p>This protocol is for the DriverTestRealm. It is an integration test
framework for drivers.</p>


### Start {#Realm.Start}

<p>Start the realm. Calling this will cause DriverTestRealm to start
servicing other protocols (like /dev/). <code>args</code> is used to configure
the DriverTestRealm.
Calling <code>Start</code> while the realm is already started will return ZX_ERR_ALREADY_BOUND.</p>


#### Request {#Realm.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#RealmArgs'>RealmArgs</a></code>
            </td>
        </tr></table>


#### Response {#Realm.Start_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_Start_Result'>Realm_Start_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Realm_Start_Response  {#Realm_Start_Response data-text="Realm_Start_Response"}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=37)*




&lt;EMPTY&gt;

### TestCaseResult  {#TestCaseResult data-text="TestCaseResult"}
*Defined in [fuchsia.driver.test/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/logger.fidl;l=11)*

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





## **TABLES**

### RealmArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmArgs data-text="RealmArgs"}


*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=11)*

<p>A list of arguments that can be used to configure DriverTestRealm.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="RealmArgs.boot">
            <td>1</td>
            <td><code>boot</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>This is what DriverManager will see as its boot directory.
Default: DriverTestRealm's package directory</p>

</td>
        </tr><tr id="RealmArgs.root_driver">
            <td>2</td>
            <td><code>root_driver</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The URL for the driver that will be bound to root.
Default: fuchsia-boot:///#driver/test-parent-sys.so
NOTE: The test parent driver is not included by default. This must
be included in your package to work correctly.</p>

</td>
        </tr><tr id="RealmArgs.use_driver_framework_v2">
            <td>3</td>
            <td><code>use_driver_framework_v2</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If this is true, then DriverManager will load DFv2 drivers.
Default: false</p>

</td>
        </tr></table>



## **UNIONS**

### Realm_Start_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Realm_Start_Result data-text="Realm_Start_Result"}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=37)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Realm_Start_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_Start_Response'>Realm_Start_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_Start_Result.err">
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
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="LOG_MESSAGE_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/logger.fidl;l=6">LOG_MESSAGE_MAX</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="TEST_CASE_NAME_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/logger.fidl;l=7">TEST_CASE_NAME_MAX</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



